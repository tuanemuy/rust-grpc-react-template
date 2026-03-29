# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Principles

- Prioritize type safety across the entire stack: Rust's type system on the backend, TypeScript on the frontend, `.proto` as the single source of truth for the API contract
- Encourage a stateless, pure functional programming style; application services are plain functions, not methods on stateful objects
- Separate concerns strictly through hexagonal architecture; business logic must never depend on infrastructure or transport details
- Errors are values, not exceptions; Rust uses `Result<T, E>` throughout, and the gRPC handler layer is the only place that converts errors into transport responses

## Tech Stack

- **Frontend**: React 19, React Router v7 (Framework mode), Tailwind CSS v4, shadcn/ui, Conform
- **Backend**: Rust (stable), tonic (gRPC), tokio (async runtime)
- **Database**: Turso (libSQL) with raw SQL queries
- **API contract**: Protocol Buffers v3, buf CLI for code generation
- **Proxy**: Envoy (gRPC-Web ↔ gRPC translation)
- **Runtime**: Node.js 22.x (frontend), Rust stable (backend)

---

## Project Structure

```
project-root/
├── proto/                              # API contract (single source of truth)
│   └── myapp/v1/
│       ├── common.proto
│       ├── user.proto
│       └── ...
│
├── backend/                            # Rust workspace
│   ├── Cargo.toml                      # [workspace] members
│   ├── crates/
│   │   ├── domain/                     # Business rules, entities, ports
│   │   ├── application/                # Use cases (application services)
│   │   ├── adapters/                   # Infrastructure implementations
│   │   └── server/                     # gRPC transport (tonic)
│   └── buf.gen.yaml
│
├── frontend/                           # React Router v7 application
│   ├── package.json
│   ├── buf.gen.yaml
│   ├── app/
│   │   ├── gen/                        # Auto-generated from proto (do not edit)
│   │   ├── lib/
│   │   │   ├── grpc-client.ts
│   │   │   └── grpc-error.ts
│   │   ├── routes/
│   │   ├── components/
│   │   │   ├── ui/                     # shadcn/ui primitives
│   │   │   └── {domain}/              # Domain-specific components
│   │   └── styles/
│   │       └── index.css
│   └── ...
│
├── envoy.yaml                          # Envoy proxy configuration
└── docker-compose.yaml
```

---

## Core Architecture

Hexagonal architecture with domain-driven design principles. The backend is a Cargo workspace with four crates, each mapping to an architectural layer.

### Layer Dependency Rule

```
server → application → domain
                ↑
           adapters → domain
```

`domain` depends on nothing. `application` depends only on `domain`. `adapters` implements traits defined in `domain`. `server` wires everything together and exposes the gRPC transport.

### Domain Layer (`crates/domain/`)

Contains business logic, types, and port definitions. Has zero external dependencies beyond `chrono`, `uuid`, and `async-trait`.

```
crates/domain/src/
├── lib.rs
├── common/
│   ├── mod.rs
│   └── error.rs                        # DomainError
└── {domain}/
    ├── mod.rs
    ├── entity.rs                       # Domain entities
    ├── value_object.rs                 # Value objects with validation
    ├── error.rs                        # Domain-specific error codes
    ├── ports.rs                        # Port traits (repository, external API)
    └── services.rs                     # Domain services for complex logic
```

#### Entity

An entity has identity and a lifecycle. Fields use value objects for validated data.

```rust
use chrono::{DateTime, Utc};
use crate::{user::value_object::{Email, UserName}};

#[derive(Debug, Clone)]
pub struct User {
    pub id: String,
    pub name: UserName,
    pub email: Email,
    pub created_at: DateTime<Utc>,
}

impl User {
    pub fn new(id: String, name: UserName, email: Email) -> Self {
        Self {
            id,
            name,
            email,
            created_at: Utc::now(),
        }
    }
}
```

#### Value Object

A value object is a validated, immutable wrapper. Construction enforces invariants and returns `Result`. Implement `AsRef<str>` and `Display` to avoid repetitive `as_str()` boilerplate across value objects.

```rust
use crate::common::error::DomainError;

#[derive(Debug, Clone, PartialEq)]
pub struct Email(String);

impl Email {
    pub fn new(value: impl Into<String>) -> Result<Self, DomainError> {
        let value = value.into();
        if !value.contains('@') || value.len() > 254 {
            return Err(DomainError::BusinessRule {
                code: "INVALID_EMAIL".into(),
                message: "Email must contain @ and be at most 254 characters".into(),
            });
        }
        Ok(Self(value))
    }
}

impl AsRef<str> for Email {
    fn as_ref(&self) -> &str {
        &self.0
    }
}

impl std::fmt::Display for Email {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        self.0.fmt(f)
    }
}
```

#### Port (Trait)

A port is a `trait` that defines the interface the domain requires from infrastructure. The domain never knows which concrete implementation backs it.

```rust
use crate::user::entity::User;
use crate::common::error::DomainError;

#[async_trait::async_trait]
pub trait UserRepository: Send + Sync {
    async fn find_by_id(&self, id: &str) -> Result<Option<User>, DomainError>;
    async fn find_all(
        &self,
        page_size: i32,
        page_token: &str,
    ) -> Result<(Vec<User>, Option<String>), DomainError>;
    async fn save(&self, user: &User) -> Result<(), DomainError>;
}
```

#### DomainError

The domain error enum distinguishes business rule violations from infrastructure failures. This prevents semantic confusion where a DB connection timeout is reported as a "business rule error".

```rust
#[derive(Debug, Clone)]
pub enum DomainError {
    /// Invariant or business rule violation (e.g., invalid email format, duplicate name)
    BusinessRule { code: String, message: String },
    /// Infrastructure failure surfaced through a port (e.g., DB timeout, network error)
    Infrastructure { code: String, message: String },
}

impl std::fmt::Display for DomainError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            Self::BusinessRule { code, message } => write!(f, "[{}] {}", code, message),
            Self::Infrastructure { code, message } => write!(f, "[{}] {}", code, message),
        }
    }
}

impl std::error::Error for DomainError {}
```

### Application Layer (`crates/application/`)

Contains use cases. Each use case is a standalone async function that takes port references and an input struct, and returns `Result<Output, AppError>`.

```
crates/application/src/
├── lib.rs
├── error.rs                            # AppError enum
└── {domain}/
    ├── mod.rs
    └── {use_case}.rs                   # One file per use case
```

#### Application Service

A use case function. It receives its dependencies as trait references — no global state, no `self`. When transactional consistency is needed (e.g., entity save + outbox), accept `&dyn UnitOfWork`.

```rust
use domain::user::{entity::User, value_object::{Email, UserName}};
use domain::common::ports::UnitOfWork;
use crate::error::AppError;

pub struct CreateUserInput {
    pub name: String,
    pub email: String,
}

pub async fn create_user(
    uow: &dyn UnitOfWork,
    input: CreateUserInput,
) -> Result<User, AppError> {
    let name = UserName::new(input.name)?;
    let email = Email::new(input.email)?;
    let id = uuid::Uuid::new_v4().to_string();
    let user = User::new(id, name, email);

    uow.user_repo().save(&user).await?;
    uow.commit().await?;

    Ok(user)
}
```

#### AppError

Application-level errors. `DomainError` is converted via a manual `From` impl that routes `BusinessRule` and `Infrastructure` to the appropriate `AppError` variants.

```rust
use thiserror::Error;
use domain::common::error::DomainError;

#[derive(Debug, Error)]
pub enum AppError {
    #[error("Not found: {0}")]
    NotFound(String),

    #[error("Conflict: {0}")]
    Conflict(String),

    #[error("Unauthenticated: {0}")]
    Unauthenticated(String),

    #[error("Forbidden: {0}")]
    Forbidden(String),

    #[error("Validation: {0}")]
    Validation(String),

    #[error("System error: {0}")]
    System(String),

    #[error("Business rule violation: {0}")]
    BusinessRule(String),
}

impl From<DomainError> for AppError {
    fn from(err: DomainError) -> Self {
        match err {
            DomainError::BusinessRule { code, message } => {
                AppError::BusinessRule(format!("[{}] {}", code, message))
            }
            DomainError::Infrastructure { code, message } => {
                AppError::System(format!("[{}] {}", code, message))
            }
        }
    }
}
```

### Adapter Layer (`crates/adapters/`)

Concrete implementations of port traits. Each adapter is namespaced by the external service it wraps.

```
crates/adapters/src/
├── lib.rs
└── turso/
    ├── mod.rs
    └── {domain}_repository.rs
```

#### Repository Implementation

Adapters use `DomainError::Infrastructure` for infrastructure failures (DB errors, network timeouts) and let `DomainError::BusinessRule` propagate naturally from value object construction.

```rust
use async_trait::async_trait;
use domain::user::{entity::User, ports::UserRepository, value_object::{Email, UserName}};
use domain::common::error::DomainError;
use libsql::Connection;

pub struct TursoUserRepository {
    conn: Connection,
}

impl TursoUserRepository {
    pub fn new(conn: Connection) -> Self {
        Self { conn }
    }

    fn db_err(e: impl std::fmt::Display) -> DomainError {
        DomainError::Infrastructure {
            code: "DB_ERROR".into(),
            message: e.to_string(),
        }
    }
}

#[async_trait]
impl UserRepository for TursoUserRepository {
    async fn find_by_id(&self, id: &str) -> Result<Option<User>, DomainError> {
        let mut rows = self.conn
            .query("SELECT id, name, email, created_at FROM users WHERE id = ?1", [id])
            .await
            .map_err(Self::db_err)?;

        match rows.next().await {
            Ok(Some(row)) => {
                let id: String = row.get(0).map_err(Self::db_err)?;
                let name = UserName::new(row.get::<String>(1).map_err(Self::db_err)?)?;
                let email = Email::new(row.get::<String>(2).map_err(Self::db_err)?)?;
                let created_at_str: String = row.get(3).map_err(Self::db_err)?;
                let created_at = chrono::DateTime::parse_from_rfc3339(&created_at_str)
                    .map(|dt| dt.with_timezone(&chrono::Utc))
                    .map_err(Self::db_err)?;

                Ok(Some(User { id, name, email, created_at }))
            }
            _ => Ok(None),
        }
    }

    async fn save(&self, user: &User) -> Result<(), DomainError> {
        self.conn
            .execute(
                "INSERT INTO users (id, name, email, created_at) VALUES (?1, ?2, ?3, ?4)",
                [
                    &user.id,
                    user.name.as_ref(),
                    user.email.as_ref(),
                    &user.created_at.to_rfc3339(),
                ],
            )
            .await
            .map_err(Self::db_err)?;
        Ok(())
    }

    async fn find_all(
        &self,
        page_size: i32,
        page_token: &str,
    ) -> Result<(Vec<User>, Option<String>), DomainError> {
        // Cursor strategy: Base64-encode "created_at|id" as the opaque page token.
        // The cursor points to the last item of the previous page.
        let (query, params): (&str, Vec<String>) = if page_token.is_empty() {
            (
                "SELECT id, name, email, created_at FROM users \
                 ORDER BY created_at DESC, id DESC LIMIT ?1",
                vec![(page_size + 1).to_string()],
            )
        } else {
            let decoded = String::from_utf8(
                base64::engine::general_purpose::STANDARD
                    .decode(page_token)
                    .map_err(|e| DomainError::BusinessRule {
                        code: "INVALID_PAGE_TOKEN".into(),
                        message: e.to_string(),
                    })?,
            )
            .map_err(|e| DomainError::BusinessRule {
                code: "INVALID_PAGE_TOKEN".into(),
                message: e.to_string(),
            })?;
            let parts: Vec<&str> = decoded.splitn(2, '|').collect();
            if parts.len() != 2 {
                return Err(DomainError::BusinessRule {
                    code: "INVALID_PAGE_TOKEN".into(),
                    message: "Malformed cursor".into(),
                });
            }
            (
                "SELECT id, name, email, created_at FROM users \
                 WHERE (created_at, id) < (?2, ?3) \
                 ORDER BY created_at DESC, id DESC LIMIT ?1",
                vec![
                    (page_size + 1).to_string(),
                    parts[0].to_string(),
                    parts[1].to_string(),
                ],
            )
        };

        let mut rows = self.conn
            .query(query, params.iter().map(|s| s.as_str()).collect::<Vec<_>>())
            .await
            .map_err(Self::db_err)?;

        let mut users = Vec::new();
        while let Ok(Some(row)) = rows.next().await {
            let id: String = row.get(0).map_err(Self::db_err)?;
            let name = UserName::new(row.get::<String>(1).map_err(Self::db_err)?)?;
            let email = Email::new(row.get::<String>(2).map_err(Self::db_err)?)?;
            let created_at_str: String = row.get(3).map_err(Self::db_err)?;
            let created_at = chrono::DateTime::parse_from_rfc3339(&created_at_str)
                .map(|dt| dt.with_timezone(&chrono::Utc))
                .map_err(Self::db_err)?;
            users.push(User { id, name, email, created_at });
        }

        // If we fetched page_size + 1 rows, there is a next page
        let next_token = if users.len() > page_size as usize {
            users.truncate(page_size as usize);
            let last = users.last().unwrap();
            let cursor = format!("{}|{}", last.created_at.to_rfc3339(), last.id);
            Some(base64::engine::general_purpose::STANDARD.encode(cursor))
        } else {
            None
        };

        Ok((users, next_token))
    }
}
```

#### Cursor-Based Pagination Strategy

- **Cursor format**: `Base64("{created_at_rfc3339}|{id}")` — opaque to the client
- **Ordering**: `ORDER BY created_at DESC, id DESC` (most recent first, tie-break by ID)
- **Fetch N+1**: Request `page_size + 1` rows; if the extra row exists, a next page is available
- **Stability**: Using `(created_at, id)` as the cursor ensures stable pagination even with concurrent inserts
- **Timestamp generation**: Prefer DB-side `DEFAULT` clauses (e.g., `DEFAULT CURRENT_TIMESTAMP`) over app-side `Utc::now()` for `created_at`. This eliminates clock skew issues across multiple app instances that can cause pagination ordering inconsistencies

Adapters use `DomainError::Infrastructure` for infrastructure failures and let `DomainError::BusinessRule` propagate from value object construction or invalid input.

### Server Layer (`crates/server/`)

The gRPC transport layer. Wires dependencies, translates between protobuf messages and domain types, and maps `AppError` to `tonic::Status`.

```
crates/server/src/
├── main.rs                             # Entrypoint, DI wiring
├── build.rs                            # tonic-build proto compilation
└── handlers/
    ├── mod.rs
    └── {domain}_handler.rs             # gRPC service implementation
```

#### Error Mapping (AppError → tonic::Status)

```rust
use application::error::AppError;
use tonic::Status;

pub fn to_status(err: AppError) -> Status {
    match err {
        AppError::NotFound(msg) => Status::not_found(msg),
        AppError::Conflict(msg) => Status::already_exists(msg),
        AppError::Validation(msg) => Status::invalid_argument(msg),
        AppError::Unauthenticated(msg) => Status::unauthenticated(msg),
        AppError::Forbidden(msg) => Status::permission_denied(msg),
        AppError::BusinessRule(msg) => Status::failed_precondition(msg),
        AppError::System(msg) => Status::internal(msg),
    }
}
```

#### Type Conversion (Domain Entity ↔ Protobuf Message)

Conversion functions live in the handler file, colocated with the handler that uses them.

```rust
fn to_pb_user(user: domain::user::entity::User) -> pb::User {
    pb::User {
        id: user.id,
        name: user.name.to_string(),
        email: user.email.to_string(),
        created_at: Some(prost_types::Timestamp {
            seconds: user.created_at.timestamp(),
            nanos: user.created_at.timestamp_subsec_nanos() as i32,
        }),
    }
}
```

#### gRPC Handler

Handlers hold `libsql::Database` (not `Connection`) to ensure thread safety. Each request creates a new `Connection` via `db.connect()`, which is lightweight for Turso's remote mode (HTTP-based).

```rust
pub struct UserHandler {
    db: libsql::Database,
}

impl UserHandler {
    pub fn new(db: libsql::Database) -> Self {
        Self { db }
    }
}

#[tonic::async_trait]
impl UserService for UserHandler {
    async fn create_user(
        &self,
        request: Request<CreateUserRequest>,
    ) -> Result<Response<CreateUserResponse>, Status> {
        let conn = self.db.connect()
            .map_err(|e| Status::internal(e.to_string()))?;
        let uow = TursoUnitOfWork::begin(&conn)
            .await
            .map_err(|e| to_status(AppError::from(e)))?;

        let req = request.into_inner();
        let input = application::user::create_user::CreateUserInput {
            name: req.name,
            email: req.email,
        };
        let user = application::user::create_user::create_user(
            &uow,
            input,
        )
        .await
        .map_err(to_status)?;

        Ok(Response::new(CreateUserResponse {
            user: Some(to_pb_user(user)),
        }))
    }
}
```

#### Entrypoint and DI Wiring

Dependency injection is explicit in `main.rs`. `Database` is passed to handlers — each request creates its own `Connection` and `UnitOfWork`.

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let db = libsql::Builder::new_remote(
        std::env::var("TURSO_URL")?,
        std::env::var("TURSO_AUTH_TOKEN")?,
    )
    .build()
    .await?;

    // Database (not Connection) is passed to handlers for thread safety.
    // Each request calls db.connect() to get its own Connection.
    let user_handler = UserHandler::new(db.clone());

    Server::builder()
        .add_service(UserServiceServer::new(user_handler))
        .serve("0.0.0.0:50051".parse()?)
        .await?;

    Ok(())
}
```

---

## API Contract (Protocol Buffers)

### Directory Layout

```
proto/
└── myapp/v1/
    ├── common.proto                    # Shared messages (ErrorDetail, Pagination, etc.)
    ├── user.proto                      # User domain service and messages
    └── {domain}.proto
```

### Conventions

- Package name: `myapp.v1` (versioned)
- Service name: `{Domain}Service` (e.g., `UserService`)
- RPC naming: verb + noun (e.g., `CreateUser`, `GetUser`, `ListUsers`)
- Request/Response: `{RpcName}Request` / `{RpcName}Response`
- List RPCs return `repeated {Entity}` plus `string next_page_token`
- Timestamps use `google.protobuf.Timestamp`

### Example

```protobuf
syntax = "proto3";
package myapp.v1;

import "google/protobuf/timestamp.proto";

message User {
  string id = 1;
  string name = 2;
  string email = 3;
  google.protobuf.Timestamp created_at = 4;
}

message CreateUserRequest {
  string name = 1;
  string email = 2;
}

message CreateUserResponse {
  User user = 1;
}

message GetUserRequest {
  string id = 1;
}

message GetUserResponse {
  User user = 1;
}

message ListUsersRequest {
  int32 page_size = 1;
  string page_token = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  string next_page_token = 2;
}

service UserService {
  rpc CreateUser(CreateUserRequest) returns (CreateUserResponse);
  rpc GetUser(GetUserRequest) returns (GetUserResponse);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
}
```

### Code Generation

**Rust (backend):**

```rust
// crates/server/build.rs
fn main() -> Result<(), Box<dyn std::error::Error>> {
    tonic_build::configure()
        .build_server(true)
        .compile_protos(
            &["../../../proto/myapp/v1/user.proto"],
            &["../../../proto"],
        )?;
    Ok(())
}
```

**TypeScript (frontend):**

```yaml
# frontend/buf.gen.yaml
version: v2
plugins:
  - local: protoc-gen-es
    out: app/gen
    opt: target=ts
  - local: protoc-gen-connect-es
    out: app/gen
    opt: target=ts
inputs:
  - directory: ../proto
```

```bash
cd frontend && npx buf generate
```

Generated files go to `frontend/app/gen/` and must not be manually edited.

---

## Frontend Architecture

### gRPC-Web Client

The frontend communicates with the Rust backend via gRPC-Web through Envoy proxy. Because React Router v7 `loader`/`action` functions run on the server (SSR), the transport must be environment-aware: SSR can bypass Envoy and connect directly to the gRPC backend, while the browser must go through Envoy for gRPC-Web translation.

The transport instance is created once at module level (singleton) so SSR requests reuse the same HTTP/2 connection instead of opening a new one per request. This is critical for performance under high load.

```typescript
// frontend/app/lib/grpc-client.ts
import { createClient } from "@connectrpc/connect";
import { createGrpcWebTransport } from "@connectrpc/connect-web";
import { createConnectTransport } from "@connectrpc/connect-node";
import { UserService } from "~/gen/myapp/v1/user_connect";

// Singleton transport — reused across all SSR requests to avoid
// per-request connection overhead.
function createTransport() {
  if (typeof window === "undefined") {
    // SSR: connect directly to gRPC backend (no Envoy needed)
    return createConnectTransport({
      baseUrl: process.env.GRPC_ENDPOINT ?? "http://localhost:50051",
      httpVersion: "2",
    });
  }
  // Browser: go through Envoy (gRPC-Web → gRPC translation)
  return createGrpcWebTransport({
    baseUrl: import.meta.env.VITE_GRPC_ENDPOINT ?? "http://localhost:8080",
  });
}

const transport = createTransport();

export const userClient = createClient(UserService, transport);
```

> **Note**: `@connectrpc/connect-node` is a server-only dependency. It must be added to `package.json` and will be tree-shaken from the browser bundle by the bundler. The module-level `transport` singleton ensures HTTP/2 connection reuse during SSR — do not create transports inside `loader`/`action` functions.

### Routes and Server Functions

React Router v7 `loader` and `action` call the gRPC client. All gRPC calls are wrapped with `handleGrpcError` for consistent error handling.

```typescript
// frontend/app/routes/users.tsx
import type { Route } from "./+types/users";
import { userClient } from "~/lib/grpc-client";
import { handleGrpcError } from "~/lib/grpc-error";

export async function loader({ request }: Route.LoaderArgs) {
  try {
    const { users } = await userClient.listUsers({ pageSize: 20 });
    return { users };
  } catch (err) {
    return handleGrpcError(err);
  }
}

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  try {
    const { user } = await userClient.createUser({
      name: formData.get("name") as string,
      email: formData.get("email") as string,
    });
    return { user };
  } catch (err) {
    return handleGrpcError(err);
  }
}

export default function UsersPage({ loaderData }: Route.ComponentProps) {
  const { users } = loaderData;
  return (
    <div>
      <h1>Users</h1>
      <ul>
        {users.map((u) => (
          <li key={u.id}>
            {u.name} ({u.email})
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Error Handling in the Frontend

gRPC errors are handled through a shared `handleGrpcError` utility that enforces consistent error mapping across all routes. The utility distinguishes between page-level errors (delegated to React Router's `ErrorBoundary` via `throw new Response`) and inline errors (returned as data for in-component display).

| gRPC Code | Action | Reason |
|---|---|---|
| `NotFound`, `Unauthenticated`, `PermissionDenied` | `throw new Response()` → ErrorBoundary | Page-level errors requiring a dedicated error screen |
| `InvalidArgument`, `FailedPrecondition`, `AlreadyExists` | `return { error }` → component | Validation/business rule violations displayed inline |
| `Internal`, `Unavailable`, others | `throw new Response("...", { status: 500 })` → ErrorBoundary | System errors prompting user to retry |

```typescript
// frontend/app/lib/grpc-error.ts
import { ConnectError, Code } from "@connectrpc/connect";

/** Handles gRPC errors consistently across all routes.
 *  Page-level errors throw a Response (caught by ErrorBoundary).
 *  Validation errors return an object for inline display. */
export function handleGrpcError(err: unknown): { error: string } {
  if (!(err instanceof ConnectError)) {
    throw err;
  }

  switch (err.code) {
    case Code.NotFound:
      throw new Response("Not Found", { status: 404 });
    case Code.Unauthenticated:
      throw new Response("Unauthorized", { status: 401 });
    case Code.PermissionDenied:
      throw new Response("Forbidden", { status: 403 });
    case Code.InvalidArgument:
    case Code.FailedPrecondition:
    case Code.AlreadyExists:
      return { error: err.message };
    default:
      throw new Response("Internal Server Error", { status: 500 });
  }
}
```

Usage in routes:

```typescript
import { handleGrpcError } from "~/lib/grpc-error";

export async function loader({ params }: Route.LoaderArgs) {
  try {
    const { user } = await userClient.getUser({ id: params.id });
    return { user };
  } catch (err) {
    return handleGrpcError(err);
  }
}
```

### UI Components

- `app/components/ui/`: Reusable UI primitives (shadcn/ui)
- `app/components/{domain}/`: Domain-specific components
- Styling: Tailwind CSS v4, styles entry point at `app/styles/index.css`

---

## Error Handling

### Design Principle

Errors are values. The Rust backend never panics in business logic. Each layer defines its own error type, and errors flow upward through `Result`, converting at layer boundaries.

### By Layer

| Layer       | Error Type           | Mechanism                                    |
| ----------- | -------------------- | -------------------------------------------- |
| Domain      | `DomainError`        | `BusinessRule { code, msg }` for invariant violations |
| Adapter     | `DomainError`        | `Infrastructure { code, msg }` for DB/network failures; `BusinessRule` propagates from value objects |
| Application | `AppError`           | `From<DomainError>`: `BusinessRule` → `AppError::BusinessRule`, `Infrastructure` → `AppError::System` |
| Server      | `tonic::Status`      | Convert `AppError` → `Status` in handler      |
| Frontend    | `ConnectError`       | `handleGrpcError()`: page errors → `throw Response` (ErrorBoundary), validation → `return { error }` (inline) |

### Error Flow

```
Domain (DomainError::BusinessRule)
  ↓
Adapter (DomainError::Infrastructure for infra, BusinessRule propagates)
  ↓  From<DomainError>
Application (AppError — BusinessRule or System)
  ↓  to_status()
Server (tonic::Status)
  ↓  gRPC-Web
Frontend (ConnectError → handleGrpcError() → Response throw or inline error)
```

---

## Event Handling (Outbox Pattern)

Ensures consistency between entity changes and event publishing. The entity mutation and outbox insert must happen in the **same transaction** — without this guarantee, the outbox pattern provides no benefit.

### UnitOfWork Port

A `UnitOfWork` trait provides transactional access to all repositories and explicit `commit()`/`rollback()` control. This replaces the previous `TransactionManager` + `TransactionContext` split, which added unnecessary complexity from lifetime and trait object constraints without practical benefit.

**Domain layer (port definition):**

```rust
// crates/domain/src/common/ports.rs
#[async_trait::async_trait]
pub trait UnitOfWork: Send + Sync {
    fn user_repo(&self) -> &dyn UserRepository;
    fn outbox_repo(&self) -> &dyn OutboxRepository;
    // Add new repository accessors here as domains grow
    async fn commit(&self) -> Result<(), DomainError>;
    async fn rollback(&self) -> Result<(), DomainError>;
}
```

**Adapter layer (implementation):**

`Transaction` is shared across repositories via `Arc`. Each repository receives an `Arc<libsql::Transaction>` at construction time, avoiding self-referential lifetime issues. Since `Transaction` methods (`execute`, `query`) take `&self`, no `Mutex` is needed.

```rust
// crates/adapters/src/turso/unit_of_work.rs
use std::sync::Arc;

pub struct TursoUnitOfWork {
    tx: Arc<libsql::Transaction>,
    user_repo: TursoUserRepository,
    outbox_repo: TursoOutboxRepository,
}

impl TursoUnitOfWork {
    pub async fn begin(conn: &Connection) -> Result<Self, DomainError> {
        let tx = Arc::new(
            conn.transaction().await.map_err(|e| DomainError::Infrastructure {
                code: "TX_BEGIN_ERROR".into(),
                message: e.to_string(),
            })?
        );
        Ok(Self {
            user_repo: TursoUserRepository::new(Arc::clone(&tx)),
            outbox_repo: TursoOutboxRepository::new(Arc::clone(&tx)),
            tx,
        })
    }
}

#[async_trait]
impl UnitOfWork for TursoUnitOfWork {
    fn user_repo(&self) -> &dyn UserRepository {
        &self.user_repo
    }
    fn outbox_repo(&self) -> &dyn OutboxRepository {
        &self.outbox_repo
    }
    async fn commit(&self) -> Result<(), DomainError> {
        self.tx.commit().await.map_err(|e| DomainError::Infrastructure {
            code: "TX_COMMIT_ERROR".into(),
            message: e.to_string(),
        })
    }
    async fn rollback(&self) -> Result<(), DomainError> {
        self.tx.rollback().await.map_err(|e| DomainError::Infrastructure {
            code: "TX_ROLLBACK_ERROR".into(),
            message: e.to_string(),
        })
    }
}
```

> **Note**: Repositories used inside `UnitOfWork` hold `Arc<libsql::Transaction>`, while standalone repositories (for read-only queries outside transactions) hold `Connection` directly. If `Transaction::commit()` consumes `self`, wrap the transaction in `Option<Arc<Transaction>>` and `take()` it on commit.

### Use Case with Transactional Outbox

The entity save and outbox store happen within a single transaction scope. The `UnitOfWork` makes this flat and readable — no `Box::pin` or closure gymnastics needed.

```rust
// crates/application/src/user/create_user.rs
pub async fn create_user(
    uow: &dyn UnitOfWork,
    input: CreateUserInput,
) -> Result<User, AppError> {
    let name = UserName::new(input.name)?;
    let email = Email::new(input.email)?;
    let id = uuid::Uuid::new_v4().to_string();
    let user = User::new(id, name, email);

    uow.user_repo().save(&user).await?;
    uow.outbox_repo()
        .store(OutboxEvent::user_created(&user))
        .await?;
    uow.commit().await?;

    Ok(user)
}
```

### Event Relay Worker

Runs as a `tokio::spawn` background task that polls unpublished events and forwards them. Publish failures use a max retry count; events exceeding the limit are logged as dead letters to prevent indefinite retention.

When a batch returns full (`BATCH_SIZE` items), the worker immediately re-polls without waiting — this prevents delay accumulation under high event throughput. The fixed interval only applies when the queue is near-empty.

```rust
// crates/application/src/workers/event_relay_worker.rs
const MAX_RETRIES: i32 = 5;
const BATCH_SIZE: i32 = 100;

pub async fn run_event_relay(
    outbox: Arc<dyn OutboxRepository>,
    publisher: Arc<dyn EventPublisher>,
    interval: std::time::Duration,
) {
    loop {
        let events = match outbox.fetch_pending(BATCH_SIZE).await {
            Ok(events) => events,
            Err(e) => {
                tracing::error!(error = %e, "Failed to fetch pending events");
                tokio::time::sleep(interval).await;
                continue;
            }
        };

        let batch_was_full = events.len() >= BATCH_SIZE as usize;

        for event in events {
            if event.retry_count >= MAX_RETRIES {
                tracing::error!(
                    event_id = %event.id,
                    event_type = %event.event_type,
                    "Dead letter: event exceeded max retries, skipping"
                );
                let _ = outbox.mark_dead_letter(&event.id).await;
                continue;
            }

            match publisher.publish(&event).await {
                Ok(()) => {
                    let _ = outbox.mark_published(&event.id).await;
                }
                Err(e) => {
                    tracing::warn!(
                        event_id = %event.id,
                        retry_count = event.retry_count,
                        error = %e,
                        "Publish failed, will retry"
                    );
                    let _ = outbox.increment_retry(&event.id).await;
                }
            }
        }

        if !batch_was_full {
            // Queue is near-empty — wait before next poll
            tokio::time::sleep(interval).await;
        }
        // If batch was full, immediately re-poll to drain the queue
    }
}
```

The `OutboxRepository` port must support retry tracking:

```rust
#[async_trait::async_trait]
pub trait OutboxRepository: Send + Sync {
    async fn store(&self, event: OutboxEvent) -> Result<(), DomainError>;
    async fn fetch_pending(&self, batch_size: i32) -> Result<Vec<OutboxEvent>, DomainError>;
    async fn mark_published(&self, event_id: &str) -> Result<(), DomainError>;
    async fn increment_retry(&self, event_id: &str) -> Result<(), DomainError>;
    async fn mark_dead_letter(&self, event_id: &str) -> Result<(), DomainError>;
}
```

---

## Infrastructure

### Envoy Proxy

Translates gRPC-Web (HTTP/1.1, browser) to gRPC (HTTP/2, tonic). Required because browsers cannot make raw HTTP/2 requests.

```yaml
# envoy.yaml
static_resources:
  listeners:
    - name: listener_0
      address:
        socket_address:
          address: 0.0.0.0
          port_value: 8080
      filter_chains:
        - filters:
            - name: envoy.filters.network.http_connection_manager
              typed_config:
                "@type": type.googleapis.com/envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager
                codec_type: AUTO
                stat_prefix: ingress_http
                route_config:
                  name: local_route
                  virtual_hosts:
                    - name: local_service
                      domains: ["*"]
                      routes:
                        - match: { prefix: "/" }
                          route:
                            cluster: grpc_backend
                            timeout: 30s
                      cors:
                        allow_origin_string_match:
                          - prefix: "http://localhost"
                        allow_methods: GET, PUT, DELETE, POST, OPTIONS
                        allow_headers: keep-alive,user-agent,cache-control,content-type,content-transfer-encoding,x-accept-content-transfer-encoding,x-accept-response-streaming,x-user-agent,x-grpc-web,grpc-timeout
                        expose_headers: grpc-status,grpc-message
                        max_age: "1728000"
                http_filters:
                  - name: envoy.filters.http.grpc_web
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.grpc_web.v3.GrpcWeb
                  - name: envoy.filters.http.cors
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.cors.v3.CorsPolicy
                  - name: envoy.filters.http.router
                    typed_config:
                      "@type": type.googleapis.com/envoy.extensions.filters.http.router.v3.Router
  clusters:
    - name: grpc_backend
      type: LOGICAL_DNS
      lb_policy: ROUND_ROBIN
      typed_extension_protocol_options:
        envoy.extensions.upstreams.http.v3.HttpProtocolOptions:
          "@type": type.googleapis.com/envoy.extensions.upstreams.http.v3.HttpProtocolOptions
          explicit_http_config:
            http2_protocol_options: {}
      load_assignment:
        cluster_name: grpc_backend
        endpoints:
          - lb_endpoints:
              - endpoint:
                  address:
                    socket_address:
                      address: host.docker.internal
                      port_value: 50051
```

### Docker Compose

```yaml
# docker-compose.yaml
services:
  envoy:
    image: envoyproxy/envoy:v1.31-latest
    ports:
      - "8080:8080"
    volumes:
      - ./envoy.yaml:/etc/envoy/envoy.yaml
    command: /usr/local/bin/envoy -c /etc/envoy/envoy.yaml
```

---

## Development Commands

### Backend (Rust)

```bash
cd backend

cargo build                             # Build all crates
cargo test                              # Run all tests
cargo test -p domain                    # Run domain tests only
cargo test -p application               # Run application tests only
cargo clippy -- -D warnings             # Lint
cargo fmt --check                       # Format check
cargo fmt                               # Format
cargo run -p server                     # Start gRPC server
```

### Frontend (TypeScript)

```bash
cd frontend

pnpm dev                                # Start dev server
pnpm build                              # Production build
pnpm lint                               # Lint with Biome
pnpm lint:fix                           # Lint and auto-fix
pnpm format                             # Format with Biome
pnpm format:check                       # Check formatting
pnpm typecheck                          # Type check with tsc
pnpm test                               # Run tests with Vitest
pnpm gen                                # Regenerate proto types (buf generate)
```

### Code Quality Checklist

After making changes, run:

**Backend:**

```bash
cargo fmt && cargo clippy -- -D warnings && cargo test
```

**Frontend:**

```bash
pnpm lint:fix && pnpm format && pnpm typecheck
```

---

## Testing

### Backend

- **Domain tests**: Pure unit tests. No I/O, no mocks. Test entities, value objects, and domain services directly.
- **Application tests**: Use mock implementations of port traits. Test use case logic in isolation.
- **Adapter tests**: Integration tests against a real Turso/SQLite instance. Use `#[cfg(test)]` modules with test fixtures.
- **Server tests**: Use `tonic::transport::Channel` to make real gRPC calls against an in-process server with mock adapters.

```rust
// Example: domain unit test
#[cfg(test)]
mod tests {
    use super::*;
    use domain::common::error::DomainError;

    #[test]
    fn email_rejects_missing_at_sign() {
        let result = Email::new("invalid");
        assert!(result.is_err());
        match result.unwrap_err() {
            DomainError::BusinessRule { code, .. } => assert_eq!(code, "INVALID_EMAIL"),
            other => panic!("Expected BusinessRule, got {:?}", other),
        }
    }

    #[test]
    fn email_accepts_valid_address() {
        let result = Email::new("user@example.com");
        assert!(result.is_ok());
    }
}
```

```rust
// Example: application test with mock
#[cfg(test)]
mod tests {
    use super::*;
    use domain::user::ports::UserRepository;
    use domain::common::error::DomainError;
    use std::sync::Mutex;

    struct MockUserRepo {
        users: Mutex<Vec<User>>,
    }

    #[async_trait::async_trait]
    impl UserRepository for MockUserRepo {
        async fn save(&self, user: &User) -> Result<(), DomainError> {
            self.users.lock().unwrap().push(user.clone());
            Ok(())
        }
        // ... other methods
    }

    #[tokio::test]
    async fn create_user_stores_user() {
        let repo = MockUserRepo { users: Mutex::new(vec![]) };
        let input = CreateUserInput {
            name: "Alice".into(),
            email: "alice@example.com".into(),
        };
        let result = create_user(&repo, input).await;
        assert!(result.is_ok());
        assert_eq!(repo.users.lock().unwrap().len(), 1);
    }
}
```

### Frontend

- **Unit tests**: Vitest for components and utility functions
- **Domain-scoped tests**: `TEST_DOMAIN={domain} pnpm test:domain`

---

## Adding a New Domain

1. **Define the proto** in `proto/myapp/v1/{domain}.proto` — messages, request/response types, and service
2. **Generate code** — run `buf generate` (frontend) and `cargo build -p server` (backend, triggers `build.rs`)
3. **Domain crate** — add `crates/domain/src/{domain}/` with `entity.rs`, `value_object.rs`, `ports.rs`, `error.rs`
4. **Application crate** — add `crates/application/src/{domain}/` with one file per use case
5. **Adapter crate** — add `crates/adapters/src/turso/{domain}_repository.rs` implementing the port trait
6. **Server crate** — add `crates/server/src/handlers/{domain}_handler.rs`, register the service in `main.rs`
7. **Frontend** — import the generated client from `~/gen/`, create route with `loader`/`action`

---

## Key Dependencies

### Backend (Cargo)

| Crate          | Purpose                     | Used in         |
| -------------- | --------------------------- | --------------- |
| `tonic`        | gRPC server framework       | server          |
| `prost`        | Protobuf serialization      | server          |
| `prost-types`  | Well-known protobuf types   | server          |
| `tonic-build`  | Proto → Rust code gen       | server (build)  |
| `tokio`        | Async runtime               | server, adapters|
| `async-trait`  | Async trait support         | domain, adapters|
| `thiserror`    | Derive Error implementations| application     |
| `chrono`       | Date/time types             | domain          |
| `uuid`         | ID generation               | application     |
| `libsql`       | Turso/SQLite driver         | adapters        |
| `base64`       | Cursor encoding/decoding    | adapters        |

### Frontend (npm)

| Package                        | Purpose                    |
| ------------------------------ | -------------------------- |
| `@connectrpc/connect`          | Connect/gRPC-Web client    |
| `@connectrpc/connect-web`      | Browser transport          |
| `@connectrpc/connect-node`     | Node.js transport (SSR)    |
| `@bufbuild/protobuf`           | Protobuf runtime           |
| `@bufbuild/buf` (dev)          | Proto management CLI        |
| `@bufbuild/protoc-gen-es` (dev)| Message code gen           |
| `@connectrpc/protoc-gen-connect-es` (dev) | Service code gen |
