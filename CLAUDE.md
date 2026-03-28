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
│   │   │   └── grpc-client.ts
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
│   └── error.rs                        # BusinessRuleError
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

A value object is a validated, immutable wrapper. Construction enforces invariants and returns `Result`.

```rust
use crate::common::error::BusinessRuleError;

#[derive(Debug, Clone, PartialEq)]
pub struct Email(String);

impl Email {
    pub fn new(value: impl Into<String>) -> Result<Self, BusinessRuleError> {
        let value = value.into();
        if !value.contains('@') || value.len() > 254 {
            return Err(BusinessRuleError {
                code: "INVALID_EMAIL".into(),
                message: "Email must contain @ and be at most 254 characters".into(),
            });
        }
        Ok(Self(value))
    }

    pub fn as_str(&self) -> &str {
        &self.0
    }
}
```

#### Port (Trait)

A port is a `trait` that defines the interface the domain requires from infrastructure. The domain never knows which concrete implementation backs it.

```rust
use crate::user::entity::User;
use crate::common::error::BusinessRuleError;

#[async_trait::async_trait]
pub trait UserRepository: Send + Sync {
    async fn find_by_id(&self, id: &str) -> Result<Option<User>, BusinessRuleError>;
    async fn find_all(
        &self,
        page_size: i32,
        page_token: &str,
    ) -> Result<(Vec<User>, Option<String>), BusinessRuleError>;
    async fn save(&self, user: &User) -> Result<(), BusinessRuleError>;
}
```

#### BusinessRuleError

The single error type for domain-level violations.

```rust
#[derive(Debug, Clone)]
pub struct BusinessRuleError {
    pub code: String,
    pub message: String,
}

impl std::fmt::Display for BusinessRuleError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "[{}] {}", self.code, self.message)
    }
}

impl std::error::Error for BusinessRuleError {}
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

A use case function. It receives its dependencies as trait references — no global state, no `self`.

```rust
use domain::user::{entity::User, ports::UserRepository, value_object::{Email, UserName}};
use crate::error::AppError;

pub struct CreateUserInput {
    pub name: String,
    pub email: String,
}

pub async fn create_user(
    repo: &dyn UserRepository,
    input: CreateUserInput,
) -> Result<User, AppError> {
    let name = UserName::new(input.name)?;
    let email = Email::new(input.email)?;
    let id = uuid::Uuid::new_v4().to_string();
    let user = User::new(id, name, email);
    repo.save(&user).await?;
    Ok(user)
}
```

#### AppError

Application-level errors. `BusinessRuleError` is automatically converted via `From`.

```rust
use thiserror::Error;
use domain::common::error::BusinessRuleError;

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
    BusinessRule(#[from] BusinessRuleError),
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

```rust
use async_trait::async_trait;
use domain::user::{entity::User, ports::UserRepository, value_object::{Email, UserName}};
use domain::common::error::BusinessRuleError;
use libsql::Connection;

pub struct TursoUserRepository {
    conn: Connection,
}

impl TursoUserRepository {
    pub fn new(conn: Connection) -> Self {
        Self { conn }
    }
}

#[async_trait]
impl UserRepository for TursoUserRepository {
    async fn find_by_id(&self, id: &str) -> Result<Option<User>, BusinessRuleError> {
        let mut rows = self.conn
            .query("SELECT id, name, email, created_at FROM users WHERE id = ?1", [id])
            .await
            .map_err(|e| BusinessRuleError {
                code: "DB_ERROR".into(),
                message: e.to_string(),
            })?;

        match rows.next().await {
            Ok(Some(row)) => {
                let id: String = row.get(0).unwrap();
                let name = UserName::new(row.get::<String>(1).unwrap())?;
                let email = Email::new(row.get::<String>(2).unwrap())?;
                let created_at_str: String = row.get(3).unwrap();
                let created_at = chrono::DateTime::parse_from_rfc3339(&created_at_str)
                    .map(|dt| dt.with_timezone(&chrono::Utc))
                    .unwrap_or_else(|_| chrono::Utc::now());

                Ok(Some(User { id, name, email, created_at }))
            }
            _ => Ok(None),
        }
    }

    async fn save(&self, user: &User) -> Result<(), BusinessRuleError> {
        self.conn
            .execute(
                "INSERT INTO users (id, name, email, created_at) VALUES (?1, ?2, ?3, ?4)",
                [
                    &user.id,
                    user.name.as_str(),
                    user.email.as_str(),
                    &user.created_at.to_rfc3339(),
                ],
            )
            .await
            .map_err(|e| BusinessRuleError {
                code: "DB_ERROR".into(),
                message: e.to_string(),
            })?;
        Ok(())
    }

    async fn find_all(
        &self,
        page_size: i32,
        page_token: &str,
    ) -> Result<(Vec<User>, Option<String>), BusinessRuleError> {
        // cursor-based pagination implementation
        todo!()
    }
}
```

Adapters catch external system exceptions and convert them into `BusinessRuleError` or `AppError`.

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
        AppError::BusinessRule(e) => Status::failed_precondition(e.to_string()),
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
        name: user.name.as_str().to_string(),
        email: user.email.as_str().to_string(),
        created_at: Some(prost_types::Timestamp {
            seconds: user.created_at.timestamp(),
            nanos: user.created_at.timestamp_subsec_nanos() as i32,
        }),
    }
}
```

#### gRPC Handler

```rust
pub struct UserHandler {
    repo: Arc<dyn UserRepository>,
}

impl UserHandler {
    pub fn new(repo: Arc<dyn UserRepository>) -> Self {
        Self { repo }
    }
}

#[tonic::async_trait]
impl UserService for UserHandler {
    async fn create_user(
        &self,
        request: Request<CreateUserRequest>,
    ) -> Result<Response<CreateUserResponse>, Status> {
        let req = request.into_inner();
        let input = application::user::create_user::CreateUserInput {
            name: req.name,
            email: req.email,
        };
        let user = application::user::create_user::create_user(
            self.repo.as_ref(),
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

Dependency injection is explicit in `main.rs`. Adapters are constructed and passed as `Arc<dyn Trait>` to handlers.

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let db = libsql::Builder::new_remote(
        std::env::var("TURSO_URL")?,
        std::env::var("TURSO_AUTH_TOKEN")?,
    )
    .build()
    .await?;
    let conn = db.connect()?;

    let user_repo = Arc::new(TursoUserRepository::new(conn));
    let user_handler = UserHandler::new(user_repo);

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

The frontend communicates with the Rust backend via gRPC-Web through Envoy proxy. The client is configured once and shared across the application.

```typescript
// frontend/app/lib/grpc-client.ts
import { createClient } from "@connectrpc/connect";
import { createGrpcWebTransport } from "@connectrpc/connect-web";
import { UserService } from "~/gen/myapp/v1/user_connect";

const transport = createGrpcWebTransport({
  baseUrl: import.meta.env.VITE_GRPC_ENDPOINT ?? "http://localhost:8080",
});

export const userClient = createClient(UserService, transport);
```

### Routes and Server Functions

React Router v7 `loader` and `action` call the gRPC client.

```typescript
// frontend/app/routes/users.tsx
import type { Route } from "./+types/users";
import { userClient } from "~/lib/grpc-client";

export async function loader({ request }: Route.LoaderArgs) {
  const { users } = await userClient.listUsers({ pageSize: 20 });
  return { users };
}

export async function action({ request }: Route.ActionArgs) {
  const formData = await request.formData();
  const { user } = await userClient.createUser({
    name: formData.get("name") as string,
    email: formData.get("email") as string,
  });
  return { user };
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

gRPC status codes are caught and converted into user-facing responses.

```typescript
import { ConnectError, Code } from "@connectrpc/connect";

try {
  const { user } = await userClient.getUser({ id });
  return { user };
} catch (err) {
  if (err instanceof ConnectError) {
    switch (err.code) {
      case Code.NotFound:
        throw new Response("Not Found", { status: 404 });
      case Code.InvalidArgument:
        return { error: err.message };
      case Code.Unauthenticated:
        throw new Response("Unauthorized", { status: 401 });
      default:
        throw new Response("Internal Server Error", { status: 500 });
    }
  }
  throw err;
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
| Domain      | `BusinessRuleError`  | Return `Err(BusinessRuleError { code, msg })` |
| Application | `AppError`           | Return `Err(AppError::*)`, auto-converts from `BusinessRuleError` via `From` |
| Adapter     | `BusinessRuleError`  | Catch infrastructure exceptions, wrap as `BusinessRuleError` |
| Server      | `tonic::Status`      | Convert `AppError` → `Status` in handler      |
| Frontend    | `ConnectError`       | Catch `ConnectError`, map `Code` → HTTP status or form error |

### Error Flow

```
Domain (BusinessRuleError)
  ↓  #[from]
Application (AppError)
  ↓  to_status()
Server (tonic::Status)
  ↓  gRPC-Web
Frontend (ConnectError → HTTP Response or UI error)
```

---

## Event Handling (Outbox Pattern)

Ensures consistency between entity changes and event publishing.

### Port

```rust
// crates/domain/src/common/ports.rs
#[async_trait::async_trait]
pub trait OutboxRepository: Send + Sync {
    async fn store(&self, event: OutboxEvent) -> Result<(), BusinessRuleError>;
    async fn fetch_pending(&self, batch_size: i32) -> Result<Vec<OutboxEvent>, BusinessRuleError>;
    async fn mark_published(&self, event_id: &str) -> Result<(), BusinessRuleError>;
}
```

### Event Relay Worker

Runs as a `tokio::spawn` background task that polls unpublished events and forwards them.

```rust
// crates/application/src/workers/event_relay_worker.rs
pub async fn run_event_relay(
    outbox: Arc<dyn OutboxRepository>,
    publisher: Arc<dyn EventPublisher>,
    interval: std::time::Duration,
) {
    let mut ticker = tokio::time::interval(interval);
    loop {
        ticker.tick().await;
        if let Ok(events) = outbox.fetch_pending(100).await {
            for event in events {
                if publisher.publish(&event).await.is_ok() {
                    let _ = outbox.mark_published(&event.id).await;
                }
            }
        }
    }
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

    #[test]
    fn email_rejects_missing_at_sign() {
        let result = Email::new("invalid");
        assert!(result.is_err());
        assert_eq!(result.unwrap_err().code, "INVALID_EMAIL");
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
    use std::sync::Mutex;

    struct MockUserRepo {
        users: Mutex<Vec<User>>,
    }

    #[async_trait::async_trait]
    impl UserRepository for MockUserRepo {
        async fn save(&self, user: &User) -> Result<(), BusinessRuleError> {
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

### Frontend (npm)

| Package                        | Purpose                    |
| ------------------------------ | -------------------------- |
| `@connectrpc/connect`          | Connect/gRPC-Web client    |
| `@connectrpc/connect-web`      | Browser transport          |
| `@bufbuild/protobuf`           | Protobuf runtime           |
| `@bufbuild/buf` (dev)          | Proto management CLI        |
| `@bufbuild/protoc-gen-es` (dev)| Message code gen           |
| `@connectrpc/protoc-gen-connect-es` (dev) | Service code gen |
