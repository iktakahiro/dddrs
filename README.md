# dddrs

[![CI](https://github.com/iktakahiro/dddrs/actions/workflows/ci.yml/badge.svg)](https://github.com/iktakahiro/dddrs/actions/workflows/ci.yml)

English | [日本語](README.ja_JP.md)

`dddrs` is a practical **Domain-Driven Design (DDD)** and **Onion Architecture** sample application and layer-by-layer reference guide in **Rust**, built with [axum](https://github.com/tokio-rs/axum) and [SQLx](https://github.com/launchbadge/sqlx) (SQLite).

This repository is the Rust counterpart to:
- Python implementation: [dddpy](https://github.com/iktakahiro/dddpy)
- Go implementation: [oniongo](https://github.com/iktakahiro/oniongo)

### Who This Repository Is For

- Rust developers looking for a concrete, multi-crate example of DDD and Onion Architecture that goes beyond a toy single-file demo.
- Engineers familiar with [dddpy](https://github.com/iktakahiro/dddpy) or [oniongo](https://github.com/iktakahiro/oniongo) who want to see how the same Todo API translates idiomatically into Rust.
- Teams seeking a clean workspace template designed to scale across multiple domain entities and transactional use cases.

### Key Highlights

- **Type-enforced invariants:** Illegal lifecycle states are unrepresentable thanks to the `TodoState` algebraic data type (ADT) and validated newtype value objects ([Domain Layer](#1-domain-layer-cratesdomain)).
- **Enforced layer boundaries:** Each Onion Architecture layer is isolated in its own Cargo crate, and CI checks `cargo metadata` to verify dependency directions and framework boundaries ([Layer Boundaries and CI Checks](#layer-boundaries-and-ci-checks)).
- **Cross-language design comparison:** A concise side-by-side table contrasts the Rust design choices against the Python implementation in `dddpy` ([Comparison with `dddpy`](#comparison-with-dddpy)).

> **Note:** This repository is a foundational architecture sample. It intentionally omits authentication, authorization, rate limiting, and production observability. Please add those safeguards before deploying a derived service to production.

## Contents

- [Tech Stack](#tech-stack)
- [Quick Start](#quick-start)
- [Architecture Overview](#architecture-overview)
- [Layer-by-Layer Design Guide](#layer-by-layer-design-guide)
- [Comparison with `dddpy`](#comparison-with-dddpy)
- [API Reference](#api-reference)
- [Adding Another Entity](#adding-another-entity)
- [Development and Testing](#development-and-testing)
- [License](#license)

## Tech Stack

- **Language:** Rust (Edition 2024, Rust 1.101+)
- **Web Framework:** [axum](https://github.com/tokio-rs/axum) 0.8 + [Tokio](https://tokio.rs/) 1
- **Database:** [SQLx](https://github.com/launchbadge/sqlx) 0.9 + SQLite (bundled via `libsqlite3-sys`, with embedded migrations)
- **Error Handling:** [thiserror](https://github.com/dtolnay/thiserror) 2
- **Timestamps & IDs:** [chrono](https://github.com/chronotope/chrono) 0.4, [uuid](https://github.com/uuid-rs/uuid) 1
- **E2E Testing (optional):** [Hurl](https://hurl.dev/)

## Quick Start

### Prerequisites

- **Rust 1.101 or later** (install or update via [rustup](https://rustup.rs/)). SQLx 0.9 requires Rust 1.94 or later. For this upgrade, the workspace adopted the latest stable release, Rust 1.101, as its minimum. CI tests against 1.101.0.
- **A C compiler** (required to compile bundled SQLite through `libsqlite3-sys`; no external SQLite server or `sqlx-cli` installation is needed)
- `curl` and `jq` (optional, used in the walkthrough commands below)

### Run the Server

From the repository root, start the `server` binary:

```sh
cargo run --locked -p server
```

Passing `--locked` ensures Cargo resolves dependencies strictly from the committed `Cargo.lock`. On startup, the server creates `todos.db` in the current working directory (if it does not already exist), applies SQL migrations automatically, and listens for HTTP requests. You can configure the database path and listen address with environment variables:

| Environment Variable | Default | Description |
| --- | --- | --- |
| `DATABASE_URL` | `sqlite://todos.db` | SQLite connection URL |
| `BIND_ADDR` | `127.0.0.1:3000` | Listen address and port |

### Try the API

The central domain rule in this sample is straightforward: **a Todo must be started before it can be completed.**

With the server running in another terminal, walk through the lifecycle with `curl`:

```sh
BASE_URL=http://127.0.0.1:3000

# 1. Create a Todo
TODO_ID=$(curl -fsS -X POST "$BASE_URL/todos" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Buy groceries","description":"Pick up vegetables"}' \
  | jq -r .id)

# 2. Attempting to complete before starting returns 400 Bad Request
curl -sS -i -X PATCH "$BASE_URL/todos/$TODO_ID/complete"

# 3. Start -> Complete
curl -fsS -X PATCH "$BASE_URL/todos/$TODO_ID/start" | jq
curl -fsS -X PATCH "$BASE_URL/todos/$TODO_ID/complete" | jq

# 4. Fetch & Delete
curl -fsS "$BASE_URL/todos/$TODO_ID" | jq
curl -fsS -i -X DELETE "$BASE_URL/todos/$TODO_ID"
```

Step 1 returns `201 Created` with a response such as:

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "Buy groceries",
  "description": "Pick up vegetables",
  "status": "not_started",
  "created_at": 1735689600000,
  "updated_at": 1735689600000,
  "completed_at": null
}
```

Step 2 rejects the invalid transition with `400 Bad Request` (`{"detail":"Todo has not been started"}`) without modifying the stored Todo. Steps 3 and 4 then transition the Todo through `in_progress` and `completed`, fetch the final state, and delete it (`204 No Content`).

## Architecture Overview

This Cargo workspace maps each layer of **Onion Architecture** to a dedicated crate. Compile-time dependencies point strictly inward toward `domain`, so business logic remains completely decoupled from web frameworks and databases.

```mermaid
flowchart TD
    server["server (Composition Root / DI Wiring)"]
    presentation["presentation (HTTP / axum)"]
    infrastructure["infrastructure (SQLite / SQLx / UoW)"]
    application["application (Use Cases / Unit of Work Ports)"]
    domain["domain (Entities, Value Objects, Repository Ports)"]

    server --> presentation
    server --> application
    server --> infrastructure
    presentation --> application
    presentation --> domain
    infrastructure --> application
    infrastructure --> domain
    application --> domain
```

### Workspace Layout

Each layer separates entity-specific modules (`todo`) from shared cross-entity modules (`domain::error`, `application::uow`, `infrastructure::sqlite`, `presentation::error`). Module entry files (`lib.rs`, `todo.rs`, and `build.rs`) are omitted below for brevity:

```text
crates/
├── domain/                       # Pure business rules (no axum, sqlx, or serde)
│   └── src/
│       ├── error.rs              # Shared RepositoryError
│       └── todo/
│           ├── entity.rs         # Todo aggregate, TodoState ADT, TransitionError
│           ├── values.rs         # TodoId, Title, Description, ValidationError
│           └── repository.rs     # TodoRepository trait and Snapshot
├── application/                  # Single-responsibility use cases & transaction ports
│   └── src/
│       ├── uow.rs                # UnitOfWork and UnitOfWorkFactory traits
│       └── todo/                 # One struct and one execute() method per use case
│           ├── error.rs          # UseCaseError (insulates presentation from RepositoryError)
│           ├── create_todo.rs
│           ├── find_todo_by_id.rs
│           ├── find_todos.rs
│           ├── update_todo.rs
│           ├── start_todo.rs
│           ├── complete_todo.rs
│           ├── delete_todo.rs
│           └── tests.rs          # In-memory UnitOfWorkFactory use case tests
├── infrastructure/               # SQLx SQLite pool, Unit of Work, repositories, migrations
│   ├── migrations/
│   │   └── 0001_todos.sql        # Schema, status/completed_at CHECK constraints, index
│   ├── src/
│   │   ├── sqlite.rs             # Pool setup (WAL, foreign_keys) & SqliteUnitOfWorkFactory
│   │   └── todo/
│   │       ├── repository.rs     # Transaction-bound SqliteTodoRepository
│   │       └── row.rs            # TodoRow -> domain Snapshot reconstitution
│   └── tests/
│       └── concurrency.rs        # Optimistic locking, rollback, and WAL concurrency tests
├── presentation/                 # axum routers, handlers, extractors, schemas, error mapping
│   └── src/
│       ├── error.rs              # Shared ApiError (JSON {"detail": ...})
│       └── todo/
│           ├── handlers.rs       # TodoUseCases + FromRef per-handler injection
│           ├── extract.rs        # TodoPath and TodoInput extractors
│           ├── schema.rs         # TodoResponse serialization
│           └── error.rs          # UseCaseError / ValidationError -> HTTP status
└── server/                       # Composition root, binary entrypoint, integration & E2E tests
    ├── src/
    │   ├── lib.rs                # build_router() and build_sqlite_app()
    │   └── main.rs
    └── tests/
        ├── http.rs               # In-process HTTP integration tests
        ├── layers.rs             # cargo metadata architectural boundary test
        ├── e2e.rs                # Live-server Hurl runner
        └── e2e/todos.hurl        # HTTP end-to-end scenario
```

### Layer Boundaries and CI Checks

Separating layers into individual crates stops undeclared imports and circular dependencies at compile time. On top of that, [`crates/server/tests/layers.rs`](crates/server/tests/layers.rs) inspects `cargo metadata` during `cargo test` and CI to enforce both workspace dependency directions and framework isolation:

| Crate | Allowed Workspace Dependencies (`layers.rs`) |
| --- | --- |
| `domain` | None |
| `application` | `domain` |
| `infrastructure` | `application`, `domain` |
| `presentation` | `application`, `domain` |
| `server` | `presentation`, `application`, `infrastructure`, `domain` *(currently imports only the first three)* |

`layers.rs` also verifies across all dependency sections that `axum` is used only in `presentation` and `server`, and that `sqlx` is used only in `infrastructure`. By design, `serde` is also kept out of `domain` and `application`.

### Request Flow (`PATCH /todos/{id}/start`)

While compile-time dependencies always point **inward**, runtime control flows **inward to the domain and back out** to the HTTP response:

1. **Presentation** ([`handlers.rs`](crates/presentation/src/todo/handlers.rs), [`extract.rs`](crates/presentation/src/todo/extract.rs)): Parses and validates the `{id}` path segment into a `TodoId`, then extracts only `Arc<dyn StartTodoUseCase>` via axum's `FromRef`.
2. **Application** ([`start_todo.rs`](crates/application/src/todo/start_todo.rs), [`uow.rs`](crates/application/src/uow.rs)): Begins a write transaction through `UnitOfWorkFactory::begin()`, loads the `Snapshot`, invokes `Todo::start()`, saves the updated entity with optimistic locking, and commits (or rolls back if any step fails).
3. **Domain** ([`entity.rs`](crates/domain/src/todo/entity.rs)): Enforces the `NotStarted -> InProgress` lifecycle rule and returns `TransitionError` if the Todo is already started or completed.
4. **Infrastructure** ([`sqlite.rs`](crates/infrastructure/src/sqlite.rs), [`repository.rs`](crates/infrastructure/src/todo/repository.rs)): Executes the repository queries on the active SQLite `BEGIN IMMEDIATE` transaction, checking `WHERE id = ? AND version = ?` to detect concurrent edits.
5. **Server** ([`lib.rs`](crates/server/src/lib.rs)): Acts as the composition root (the single place where concrete implementations are wired together), injecting `SqliteUnitOfWorkFactory` into all use cases once at startup.

## Layer-by-Layer Design Guide

This section serves as a practical reference for what belongs in each layer—and, just as importantly, what does **not**. Every code listing below comes directly from this repository.

### Responsibility Summary

| Layer | Should Do | Should NOT Do |
| --- | --- | --- |
| **Domain** (`crates/domain`) | Model entities, value objects, invariants, domain errors, and repository traits | Depend on HTTP, JSON/`serde`, SQL/`sqlx`, or transaction control |
| **Application** (`crates/application`) | Orchestrate single-responsibility use cases (1 struct, 1 `execute` method), manage transaction boundaries (`UnitOfWork`), translate persistence errors | Duplicate entity business rules, write SQL, return HTTP status codes, or bundle unrelated operations into a monolithic service |
| **Infrastructure** (`crates/infrastructure`) | Implement `UnitOfWork` and repository traits, own SQL/migrations/pool configuration, map rows ↔ domain models | Make domain transition decisions, hardcode application limits (such as `LIMIT 20`), handle HTTP, or expose `sqlx` types outward |
| **Presentation** (`crates/presentation`) | Define routes, extract and validate payloads, call a single use case per handler, serialize responses, and map HTTP errors | Access repositories or the database directly, manage transactions, implement business rules, inspect `RepositoryError`, or construct concrete `*Impl` structs |
| **Server** (`crates/server`) | Read configuration/environment variables, wire concrete implementations into trait ports, merge routers, and start the HTTP listener | Contain business logic, depend directly on `sqlx`, or define HTTP handlers and DTOs |

---

### 1. Domain Layer (`crates/domain`)

The center of the onion. This layer models the business domain and its invariants using pure Rust types, completely independent of HTTP frameworks and databases.

#### What This Layer SHOULD Do
- Define **aggregates and entities** with private fields and behavior methods that guard invariants.
- Use Rust's **Algebraic Data Types (enums carrying data)** so illegal states cannot be constructed.
- Model **value objects** as validated newtypes (`TryFrom`, `FromStr`, `from_optional`) to prevent mixing up raw primitives.
- Define **repository traits (ports)** and domain-level error types (`TransitionError`, `ValidationError`, `RepositoryError`).
- Represent domain concepts with rich types (`DateTime<Utc>`, `TodoState`) rather than wire-format strings or integers.

#### What This Layer SHOULD NOT Do
- Do not import `axum`, `sqlx`, or `serde` (avoid `#[derive(Serialize, Deserialize)]` or `#[derive(sqlx::FromRow)]` on domain types).
- Do not hardcode database column strings or JSON representations inside entity methods (for example, returning `"not_started"` directly from `Todo`).
- Do not begin, commit, or roll back database transactions.
- Do not expose mutable `pub` fields that would let callers bypass domain invariants.

#### Code Examples

**Entity & ADT state ([`crates/domain/src/todo/entity.rs`](crates/domain/src/todo/entity.rs)):**

Placing `completed_at` inside `TodoState::Completed` guarantees at compile time that an incomplete Todo cannot hold a completion timestamp and a completed Todo always has one. `start()` and `complete()` delegate to `start_at(Utc::now())` and `complete_at(Utc::now())`, allowing unit tests to supply deterministic timestamps. `PartialEq` compares only `id`, following DDD entity identity semantics.

```rust
/// Lifecycle state of a Todo.
///
/// Storing `completed_at` inside the `Completed` variant makes illegal states
/// unrepresentable: an incomplete Todo cannot carry a completion timestamp, and
/// a completed Todo always carries one.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum TodoState {
    NotStarted,
    InProgress,
    Completed { completed_at: DateTime<Utc> },
}

#[derive(Debug, Clone, PartialEq, Eq, Error)]
pub enum TransitionError {
    #[error("Todo has not been started")]
    NotStarted,
    #[error("Todo has already been started")]
    AlreadyStarted,
    #[error("Todo has already been completed")]
    AlreadyCompleted,
}

#[derive(Debug, Clone)]
pub struct Todo {
    id: TodoId,
    title: Title,
    description: Option<Description>,
    state: TodoState,
    created_at: DateTime<Utc>,
    updated_at: DateTime<Utc>,
}

impl Todo {
    pub fn start_at(&mut self, now: DateTime<Utc>) -> Result<(), TransitionError> {
        match self.state {
            TodoState::NotStarted => {
                self.state = TodoState::InProgress;
                self.updated_at = now;
                Ok(())
            }
            TodoState::InProgress => Err(TransitionError::AlreadyStarted),
            TodoState::Completed { .. } => Err(TransitionError::AlreadyCompleted),
        }
    }

    pub fn complete_at(&mut self, now: DateTime<Utc>) -> Result<(), TransitionError> {
        match self.state {
            TodoState::NotStarted => Err(TransitionError::NotStarted),
            TodoState::InProgress => {
                self.state = TodoState::Completed { completed_at: now };
                self.updated_at = now;
                Ok(())
            }
            TodoState::Completed { .. } => Err(TransitionError::AlreadyCompleted),
        }
    }
}

impl PartialEq for Todo {
    fn eq(&self, other: &Self) -> bool {
        self.id == other.id
    }
}
```

**Value objects ([`crates/domain/src/todo/values.rs`](crates/domain/src/todo/values.rs)):**

Validation and normalization rules live inside value object constructors rather than being scattered across HTTP handlers. `Title` and `Description` count Unicode characters (`chars().count()`) rather than UTF-8 bytes, and `Description::from_optional` normalizes `Some("")` to `None` so there is only one domain representation of an absent description.

```rust
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct Title(String);

impl TryFrom<String> for Title {
    type Error = ValidationError;

    fn try_from(raw: String) -> Result<Self, Self::Error> {
        if raw.is_empty() || raw.chars().count() > 100 {
            return Err(ValidationError::Title);
        }
        Ok(Self(raw))
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct Description(String);

impl Description {
    /// Normalize an optional raw description into a domain value.
    ///
    /// Both `None` and an empty string represent an absent description (`None`),
    /// avoiding duplicate representations of emptiness.
    pub fn from_optional(raw: Option<String>) -> Result<Option<Self>, ValidationError> {
        match raw {
            None => Ok(None),
            Some(value) if value.is_empty() => Ok(None),
            Some(value) => Self::try_from(value).map(Some),
        }
    }
}
```

**Repository port & shared error ([`crates/domain/src/todo/repository.rs`](crates/domain/src/todo/repository.rs), [`crates/domain/src/error.rs`](crates/domain/src/error.rs)):**

Following the Dependency Inversion Principle, the repository trait is defined in `domain` and implemented in `infrastructure`. Each method takes `&mut self` so implementations can operate directly on an active database transaction without interior locking. `RepositoryError` lives in `domain::error` so sibling entities can reuse it.

```rust
#[derive(Debug, Clone)]
pub struct Snapshot {
    pub todo: Todo,
    pub version: i64,
}

#[async_trait]
pub trait TodoRepository: Send {
    async fn insert(&mut self, todo: &Todo) -> Result<(), RepositoryError>;
    async fn find_by_id(&mut self, id: TodoId) -> Result<Option<Snapshot>, RepositoryError>;
    async fn find_latest(&mut self, limit: u32) -> Result<Vec<Todo>, RepositoryError>;
    async fn update(&mut self, todo: &Todo, expected_version: i64) -> Result<(), RepositoryError>;
    async fn delete(&mut self, id: TodoId) -> Result<bool, RepositoryError>;
}
```

> **Design note — Why `Snapshot` exposes `version`:**
>
> Optimistic-locking versions are a persistence concern. Alternative designs either store a version field inside the aggregate itself or track loaded versions privately inside `UnitOfWork` (an identity-map pattern) to hide `version` from `domain` entirely.
>
> This sample intentionally exposes `Snapshot { todo, version }` on the repository port so the `Todo` aggregate stays free of storage metadata while `UnitOfWork` remains stateless and straightforward to read.

---

### 2. Application Layer (`crates/application`)

This layer coordinates domain objects and persistence ports to execute concrete user-facing operations. Each operation is modeled as a focused use case.

#### What This Layer SHOULD Do
- Follow the **1 Struct = 1 `execute` Method** principle: give each use case its own file, trait port, and implementation struct.
- Define **transactional boundaries** through `UnitOfWork` and `UnitOfWorkFactory`, committing on success and rolling back on error.
- Own application-level policies and defaults (such as `DEFAULT_LIST_LIMIT = 20` for listing Todos).
- Translate low-level `RepositoryError` into application-level `UseCaseError` so outer layers never depend on repository internals.
- Cover use case behavior and rollback semantics with fast unit tests backed by an in-memory `UnitOfWorkFactory`.

#### What This Layer SHOULD NOT Do
- Do not duplicate domain business rules (for instance, checking `todo.state() == TodoState::NotStarted` in a use case instead of delegating to `todo.complete()`).
- Do not depend on `infrastructure`, `presentation`, `sqlx`, or `axum`.
- Do not combine unrelated CRUD operations into a single monolithic `TodoService` struct, which quickly becomes unwieldy once use cases span multiple aggregates.
- Do not return HTTP status codes or JSON DTOs.

#### Code Examples

**Unit of Work ports ([`crates/application/src/uow.rs`](crates/application/src/uow.rs)):**

Transaction management belongs in `application`, not `domain`. Separating `begin()` (write-capable transaction) from `begin_read()` (read-only snapshot) allows database adapters such as SQLite WAL to avoid unnecessary writer lock contention on read queries. When you introduce a second entity (such as `Project`), adding one repository accessor method to `UnitOfWork` lets a single use case update both aggregates atomically.

```rust
#[async_trait]
pub trait UnitOfWork: Send {
    fn todos(&mut self) -> Box<dyn TodoRepository + '_>;

    async fn commit(self: Box<Self>) -> Result<(), RepositoryError>;
    async fn rollback(self: Box<Self>) -> Result<(), RepositoryError>;
}

#[async_trait]
pub trait UnitOfWorkFactory: Send + Sync {
    async fn begin(&self) -> Result<Box<dyn UnitOfWork>, RepositoryError>;

    async fn begin_read(&self) -> Result<Box<dyn UnitOfWork>, RepositoryError> {
        self.begin().await
    }
}
```

**Single-responsibility use case ([`crates/application/src/todo/create_todo.rs`](crates/application/src/todo/create_todo.rs)):**

```rust
#[async_trait]
pub trait CreateTodoUseCase: Send + Sync {
    async fn execute(
        &self,
        title: Title,
        description: Option<Description>,
    ) -> Result<Todo, UseCaseError>;
}

pub struct CreateTodoUseCaseImpl {
    uow_factory: Arc<dyn UnitOfWorkFactory>,
}

impl CreateTodoUseCaseImpl {
    pub fn new(uow_factory: Arc<dyn UnitOfWorkFactory>) -> Self {
        Self { uow_factory }
    }
}

#[async_trait]
impl CreateTodoUseCase for CreateTodoUseCaseImpl {
    async fn execute(
        &self,
        title: Title,
        description: Option<Description>,
    ) -> Result<Todo, UseCaseError> {
        let mut uow = self.uow_factory.begin().await?;
        let todo = Todo::new(title, description);
        let inserted = uow.todos().insert(&todo).await;
        if let Err(error) = inserted {
            let _ = uow.rollback().await;
            return Err(error.into());
        }
        uow.commit().await?;
        Ok(todo)
    }
}
```

**Shared transactional helper & state-transition use case ([`crates/application/src/todo.rs`](crates/application/src/todo.rs), [`crates/application/src/todo/start_todo.rs`](crates/application/src/todo/start_todo.rs)):**

The recurring *load → mutate → optimistic-lock update → commit/rollback* workflow is kept in a private helper inside `application::todo`, keeping each use case concise and easy to read.

```rust
async fn update_in_tx(
    uow_factory: &dyn UnitOfWorkFactory,
    id: TodoId,
    mutate: impl FnOnce(&mut Todo) -> Result<(), TransitionError>,
) -> Result<Todo, UseCaseError> {
    let mut uow = uow_factory.begin().await?;
    let result: Result<Todo, UseCaseError> = async {
        let snapshot = uow
            .todos()
            .find_by_id(id)
            .await?
            .ok_or(UseCaseError::NotFound)?;
        let mut todo = snapshot.todo;
        mutate(&mut todo)?;
        uow.todos().update(&todo, snapshot.version).await?;
        Ok(todo)
    }
    .await;

    match result {
        Ok(todo) => {
            uow.commit().await?;
            Ok(todo)
        }
        Err(error) => {
            let _ = uow.rollback().await;
            Err(error)
        }
    }
}

// crates/application/src/todo/start_todo.rs
#[async_trait]
impl StartTodoUseCase for StartTodoUseCaseImpl {
    async fn execute(&self, id: TodoId) -> Result<Todo, UseCaseError> {
        update_in_tx(self.uow_factory.as_ref(), id, Todo::start).await
    }
}
```

**Error translation ([`crates/application/src/todo/error.rs`](crates/application/src/todo/error.rs)):**

```rust
#[derive(Debug, Error)]
pub enum UseCaseError {
    #[error("Todo not found")]
    NotFound,
    #[error(transparent)]
    Transition(#[from] TransitionError),
    #[error("Todo changed since it was read")]
    Conflict,
    #[error("Unexpected repository failure")]
    Unexpected(#[source] Box<dyn Error + Send + Sync>),
}

impl From<RepositoryError> for UseCaseError {
    fn from(error: RepositoryError) -> Self {
        match error {
            RepositoryError::Conflict => Self::Conflict,
            RepositoryError::Storage(source) => Self::Unexpected(source),
        }
    }
}
```

> **Design note — Use case traits, `Arc<dyn ...>`, and `#[async_trait]`:**
>
> This repository pairs each `*UseCaseImpl` struct with a `*UseCase` trait (matching `dddpy` and `oniongo`) so presentation handlers depend only on abstractions and can be unit-tested with single-use-case stubs.
>
> Although native `async fn` in traits is stable in Rust, trait objects (`Arc<dyn ...UseCase>`, `Box<dyn UnitOfWork>`, `Box<dyn TodoRepository>`) still require dyn-compatibility. This repository therefore uses `#[async_trait]`, which boxes the returned `Future`. If a production codebase prefers static dispatch or less boilerplate, you can keep the 1-struct-1-method structure with concrete use case structs and retain traits only at the `UnitOfWork` and repository boundary.

---

### 3. Infrastructure Layer (`crates/infrastructure`)

This layer adapts external technologies—SQLite via SQLx in this repository—to the ports defined in `domain` and `application`.

#### What This Layer SHOULD Do
- Implement `UnitOfWorkFactory`, `UnitOfWork`, and repository traits (`TodoRepository`).
- Own database connection configuration (`foreign_keys`, WAL journal mode, `busy_timeout`) and SQL migrations (including schema-level `CHECK` constraints in [`migrations/0001_todos.sql`](crates/infrastructure/migrations/0001_todos.sql)).
- Map between persistence rows (`TodoRow`, SQL status strings, millisecond timestamps) and domain objects (`Todo::reconstitute`, `TodoState`, `DateTime<Utc>`).
- Apply persistence safeguards: explicit SQL column lists instead of `SELECT *`, parameterized `LIMIT ?`, and optimistic-locking `WHERE id = ? AND version = ?` updates.
- Translate `sqlx::Error` into `RepositoryError` at the boundary, mapping SQLite lock contention (`SQLITE_BUSY` / `SQLITE_BUSY_SNAPSHOT`) to `RepositoryError::Conflict` rather than an internal server error.

#### What This Layer SHOULD NOT Do
- Do not make domain decisions (such as whether a lifecycle transition is permitted).
- Do not hardcode application policies like `LIMIT 20` inside SQL queries—accept them as parameters from the use case.
- Do not expose `TodoRow`, `sqlx::Error`, or raw `Transaction` types to inner layers or `presentation`.
- Do not depend on `presentation` or `axum`.

#### Code Examples

**SQLite setup & Unit of Work implementation ([`crates/infrastructure/src/sqlite.rs`](crates/infrastructure/src/sqlite.rs)):**

Write transactions open with `BEGIN IMMEDIATE` so concurrent read-then-write updates wait politely on `busy_timeout` instead of failing immediately with `SQLITE_BUSY_SNAPSHOT`. Read-only use cases call `begin_read()`, which uses a deferred read transaction so readers do not contend for the write lock.

```rust
pub async fn connect(url: &str) -> Result<SqlitePool, sqlx::Error> {
    let options = url
        .parse::<SqliteConnectOptions>()?
        .create_if_missing(true)
        .foreign_keys(true)
        .journal_mode(SqliteJournalMode::Wal)
        .busy_timeout(Duration::from_secs(5));

    // In-memory SQLite creates an isolated database per connection unless capped at 1.
    let pool = if url == "sqlite::memory:" {
        SqlitePoolOptions::new()
            .max_connections(1)
            .connect_with(options)
            .await?
    } else {
        SqlitePool::connect_with(options).await?
    };

    sqlx::migrate!().run(&pool).await?;
    Ok(pool)
}

#[async_trait]
impl UnitOfWorkFactory for SqliteUnitOfWorkFactory {
    async fn begin(&self) -> Result<Box<dyn UnitOfWork>, RepositoryError> {
        let tx = self
            .pool
            .begin_with("BEGIN IMMEDIATE")
            .await
            .map_err(sqlite_error)?;
        Ok(Box::new(SqliteUnitOfWork { tx }))
    }

    async fn begin_read(&self) -> Result<Box<dyn UnitOfWork>, RepositoryError> {
        let tx = self.pool.begin().await.map_err(sqlite_error)?;
        Ok(Box::new(SqliteUnitOfWork { tx }))
    }
}

#[async_trait]
impl UnitOfWork for SqliteUnitOfWork {
    fn todos(&mut self) -> Box<dyn TodoRepository + '_> {
        Box::new(SqliteTodoRepository::new(&mut self.tx))
    }

    async fn commit(self: Box<Self>) -> Result<(), RepositoryError> {
        self.tx.commit().await.map_err(sqlite_error)
    }

    async fn rollback(self: Box<Self>) -> Result<(), RepositoryError> {
        self.tx.rollback().await.map_err(sqlite_error)
    }
}
```

**Transaction-bound repository & optimistic locking ([`crates/infrastructure/src/todo/repository.rs`](crates/infrastructure/src/todo/repository.rs)):**

Mapping `TodoState` to database status strings lives here rather than in `domain`, so changes to the storage schema never leak into domain types.

Both read methods start with the same `SELECT` statement. `QueryBuilder` appends fixed SQL clauses and binds the ID or limit separately with `push_bind`.

```rust
const SELECT_TODOS: &str = "SELECT id, title, description, status, created_at, updated_at, \
                                  completed_at, version FROM todos";

fn status_column(state: TodoState) -> &'static str {
    match state {
        TodoState::NotStarted => "not_started",
        TodoState::InProgress => "in_progress",
        TodoState::Completed { .. } => "completed",
    }
}

#[async_trait]
impl TodoRepository for SqliteTodoRepository<'_> {
    async fn find_latest(&mut self, limit: u32) -> Result<Vec<Todo>, RepositoryError> {
        QueryBuilder::<Sqlite>::new(SELECT_TODOS)
            .push(" ORDER BY created_at DESC, rowid DESC LIMIT ")
            .push_bind(i64::from(limit))
            .build_query_as::<TodoRow>()
            .fetch_all(&mut **self.tx)
            .await
            .map_err(sqlite_error)?
            .into_iter()
            .map(|row| Ok(Snapshot::try_from(row)?.todo))
            .collect()
    }

    async fn update(&mut self, todo: &Todo, expected_version: i64) -> Result<(), RepositoryError> {
        let result = sqlx::query(
            "UPDATE todos SET title = ?, description = ?, status = ?, updated_at = ?, completed_at = ?, version = version + 1 WHERE id = ? AND version = ?",
        )
        .bind(todo.title().as_str())
        .bind(todo.description().map(Description::as_str))
        .bind(status_column(todo.state()))
        .bind(todo.updated_at().timestamp_millis())
        .bind(todo.completed_at().map(|at| at.timestamp_millis()))
        .bind(todo.id().to_string())
        .bind(expected_version)
        .execute(&mut **self.tx)
        .await
        .map_err(sqlite_error)?;
        if result.rows_affected() == 0 {
            return Err(RepositoryError::Conflict);
        }
        Ok(())
    }
}
```

**Row-to-domain reconstitution ([`crates/infrastructure/src/todo/row.rs`](crates/infrastructure/src/todo/row.rs)):**

```rust
#[derive(sqlx::FromRow)]
pub(super) struct TodoRow {
    id: String,
    title: String,
    description: Option<String>,
    status: String,
    created_at: i64,
    updated_at: i64,
    completed_at: Option<i64>,
    version: i64,
}

impl TryFrom<TodoRow> for Snapshot {
    type Error = RepositoryError;

    fn try_from(row: TodoRow) -> Result<Self, Self::Error> {
        let id = row.id.parse().map_err(storage)?;
        let title = Title::try_from(row.title).map_err(storage)?;
        let description = Description::from_optional(row.description).map_err(storage)?;
        let created_at = timestamp_from_millis(row.created_at)?;
        let updated_at = timestamp_from_millis(row.updated_at)?;

        let state = match (row.status.as_str(), row.completed_at) {
            ("not_started", None) => TodoState::NotStarted,
            ("in_progress", None) => TodoState::InProgress,
            ("completed", Some(at)) => TodoState::Completed {
                completed_at: timestamp_from_millis(at)?,
            },
            _ => return Err(RepositoryError::Storage("Invalid stored Todo state".into())),
        };

        let todo = Todo::reconstitute(id, title, description, state, created_at, updated_at);
        Ok(Snapshot {
            todo,
            version: row.version,
        })
    }
}
```

---

### 4. Presentation Layer (`crates/presentation`)

This layer translates between HTTP (axum requests, JSON payloads, and status codes) and the application layer's use case ports.

#### What This Layer SHOULD Do
- Define HTTP routes and handlers using `axum::Router`.
- Parse and validate incoming path parameters and JSON bodies into domain value objects through custom axum extractors (`TodoPath`, `TodoInput`).
- Inject **only the single use case trait** each handler requires via axum's `FromRef`.
- Own API response DTOs (`TodoResponse`), wire formatting (millisecond timestamps and status strings), and HTTP error mapping (`UseCaseError` / `ValidationError` → `ApiError`).

#### What This Layer SHOULD NOT Do
- Do not import `infrastructure`, `sqlx`, or concrete `*UseCaseImpl` structs.
- Do not open transactions or invoke repositories directly.
- Do not implement business transition rules or duplicate domain normalization logic (delegate optional description normalization to `Description::from_optional`).
- Do not match on `domain::error::RepositoryError`—handle only `UseCaseError` and `ValidationError`.

#### Code Examples

**Custom extractors ([`crates/presentation/src/todo/extract.rs`](crates/presentation/src/todo/extract.rs)):**

Moving parsing and domain validation into custom extractors ensures handlers receive already-validated `TodoId`, `Title`, and `Option<Description>`, keeping handler bodies focused on executing their use case and formatting the response.

```rust
pub(super) struct TodoInput {
    pub title: Title,
    pub description: Option<Description>,
}

impl<S: Send + Sync> FromRequest<S> for TodoInput {
    type Rejection = ApiError;

    async fn from_request(request: Request, state: &S) -> Result<Self, ApiError> {
        #[derive(Deserialize)]
        struct Payload {
            title: String,
            description: Option<String>,
        }
        let Json(raw) = Json::<Payload>::from_request(request, state)
            .await
            .map_err(|e| ApiError(e.status(), e.body_text()))?;
        Ok(Self {
            title: Title::try_from(raw.title)?,
            description: Description::from_optional(raw.description)?,
        })
    }
}
```

**Single-use-case handler injection via `FromRef` ([`crates/presentation/src/todo/handlers.rs`](crates/presentation/src/todo/handlers.rs)):**

Because each handler extracts only its own `Arc<dyn ...UseCase>`, `start` cannot accidentally invoke `delete`, and isolated handler unit tests only need to stub one use case instead of all seven.

```rust
#[derive(Clone)]
pub struct TodoUseCases {
    pub create: Arc<dyn CreateTodoUseCase>,
    pub find_by_id: Arc<dyn FindTodoByIdUseCase>,
    pub find_todos: Arc<dyn FindTodosUseCase>,
    pub update: Arc<dyn UpdateTodoUseCase>,
    pub start: Arc<dyn StartTodoUseCase>,
    pub complete: Arc<dyn CompleteTodoUseCase>,
    pub delete: Arc<dyn DeleteTodoUseCase>,
}

impl FromRef<TodoUseCases> for Arc<dyn StartTodoUseCase> {
    fn from_ref(state: &TodoUseCases) -> Self {
        Arc::clone(&state.start)
    }
}
// (Same FromRef implementation for the remaining six use cases.)

pub fn router(usecases: TodoUseCases) -> Router {
    Router::new()
        .route("/todos", get(list).post(create))
        .route("/todos/{id}", get(find).put(update).delete(remove))
        .route("/todos/{id}/start", patch(start))
        .route("/todos/{id}/complete", patch(complete))
        .with_state(usecases)
}

async fn start(
    State(usecase): State<Arc<dyn StartTodoUseCase>>,
    TodoPath(id): TodoPath,
) -> Result<Json<TodoResponse>, ApiError> {
    Ok(Json(usecase.execute(id).await?.into()))
}
```

**Response serialization & HTTP error mapping ([`crates/presentation/src/todo/schema.rs`](crates/presentation/src/todo/schema.rs), [`crates/presentation/src/todo/error.rs`](crates/presentation/src/todo/error.rs)):**

```rust
// crates/presentation/src/todo/schema.rs
fn status_str(state: TodoState) -> &'static str {
    match state {
        TodoState::NotStarted => "not_started",
        TodoState::InProgress => "in_progress",
        TodoState::Completed { .. } => "completed",
    }
}

impl From<Todo> for TodoResponse {
    fn from(todo: Todo) -> Self {
        Self {
            id: todo.id().to_string(),
            title: todo.title().as_str().into(),
            description: todo
                .description()
                .map(Description::as_str)
                .unwrap_or_default()
                .into(),
            status: status_str(todo.state()),
            created_at: todo.created_at().timestamp_millis(),
            updated_at: todo.updated_at().timestamp_millis(),
            completed_at: todo.completed_at().map(|at| at.timestamp_millis()),
        }
    }
}

// crates/presentation/src/todo/error.rs
impl From<UseCaseError> for ApiError {
    fn from(error: UseCaseError) -> Self {
        let status = match &error {
            UseCaseError::NotFound => StatusCode::NOT_FOUND,
            UseCaseError::Transition(_) => StatusCode::BAD_REQUEST,
            UseCaseError::Conflict => StatusCode::CONFLICT,
            UseCaseError::Unexpected(cause) => {
                eprintln!("Repository error: {cause}");
                return Self(
                    StatusCode::INTERNAL_SERVER_ERROR,
                    "Internal server error".into(),
                );
            }
        };
        Self(status, error.to_string())
    }
}
```

---

### 5. Server / Composition Root (`crates/server`)

The outermost executable crate—the **only** place allowed to wire concrete implementations from `infrastructure`, `application`, and `presentation` together.

#### What This Layer SHOULD Do
- Read runtime configuration from environment variables (`DATABASE_URL`, `BIND_ADDR`).
- Instantiate concrete adapters (`SqliteUnitOfWorkFactory`) and wire them into use cases and routers in one place (`build_router` / `build_sqlite_app`).
- Reuse that exact wiring function in both `src/main.rs` and HTTP integration tests (`tests/http.rs`) so test and production dependency graphs never diverge.
- Host cross-cutting verification suites: in-process HTTP integration tests, live-server Hurl E2E tests, and the `cargo metadata` layer-boundary test (`tests/layers.rs`).

#### What This Layer SHOULD NOT Do
- Do not place domain logic, SQL queries, or HTTP handlers here.
- Do not depend directly on `sqlx` (enforced by `tests/layers.rs`).

#### Code Example

**Composition root ([`crates/server/src/lib.rs`](crates/server/src/lib.rs)):**

```rust
pub fn build_router(uow_factory: Arc<dyn UnitOfWorkFactory>) -> Router {
    let todo_usecases = TodoUseCases {
        create: Arc::new(CreateTodoUseCaseImpl::new(Arc::clone(&uow_factory))),
        find_by_id: Arc::new(FindTodoByIdUseCaseImpl::new(Arc::clone(&uow_factory))),
        find_todos: Arc::new(FindTodosUseCaseImpl::new(Arc::clone(&uow_factory))),
        update: Arc::new(UpdateTodoUseCaseImpl::new(Arc::clone(&uow_factory))),
        start: Arc::new(StartTodoUseCaseImpl::new(Arc::clone(&uow_factory))),
        complete: Arc::new(CompleteTodoUseCaseImpl::new(Arc::clone(&uow_factory))),
        delete: Arc::new(DeleteTodoUseCaseImpl::new(uow_factory)),
    };

    Router::new().merge(presentation::todo::router(todo_usecases))
}

pub async fn build_sqlite_app(database_url: &str) -> Result<Router, Box<dyn Error>> {
    let pool = sqlite::connect(database_url).await?;
    let uow_factory = Arc::new(SqliteUnitOfWorkFactory::new(pool));
    Ok(build_router(uow_factory))
}
```

---

## Comparison with `dddpy`

Both repositories implement the same Todo API and Onion Architecture, adapted to each language's strengths:

| Concept | `dddpy` (Python) | `dddrs` (Rust) |
| --- | --- | --- |
| Layer boundaries | Package conventions | Separate crates + CI `cargo metadata` direction check |
| Value objects | `@dataclass(frozen=True)` | Private-field newtypes (`TryFrom` / `FromStr`) |
| Lifecycle invariants | Runtime checks on `TodoStatus` | `TodoState` ADT (`Completed { completed_at }`) |
| Use cases | 1 class / 1 `execute` method + `Protocol` | 1 struct / 1 `execute` method + `trait` |
| Transaction management | Per-request SQLAlchemy `Session` | Explicit `UnitOfWork` / `UnitOfWorkFactory` + optimistic locking |
| DI wiring | FastAPI `Depends` | `FromRef` + composition root in `server::build_router` |

## API Reference

### Endpoints

| Method | Path | Description | Success |
| --- | --- | --- | --- |
| `POST` | `/todos` | Create a Todo | `201 Created` |
| `GET` | `/todos` | List the latest 20 Todos (newest first) | `200 OK` |
| `GET` | `/todos/{id}` | Fetch a Todo by ID | `200 OK` |
| `PUT` | `/todos/{id}` | Replace `title` and `description` | `200 OK` |
| `PATCH` | `/todos/{id}/start` | Transition `not_started` → `in_progress` | `200 OK` |
| `PATCH` | `/todos/{id}/complete` | Transition `in_progress` → `completed` | `200 OK` |
| `DELETE` | `/todos/{id}` | Delete a Todo | `204 No Content` |

### Field Rules

- `title`: Required on `POST` and `PUT`, 1–100 Unicode characters (counted by Unicode scalar value, not UTF-8 byte length).
- `description`: Optional, up to 1,000 Unicode characters. Omitting it, sending `null`, or sending `""` clears the description. Responses serialize an absent description as `""`.
- `created_at`, `updated_at`, `completed_at`: Unix timestamps in milliseconds (`completed_at` is `null` until the Todo is completed).

### Error Responses

Errors from Todo endpoints—including request extraction, validation, and use case errors—return JSON in the form `{"detail": "<message>"}`:

| Status | Meaning |
| --- | --- |
| `400 Bad Request` | Invalid lifecycle transition or malformed JSON body |
| `404 Not Found` | Todo does not exist |
| `409 Conflict` | Concurrent modification or SQLite lock contention detected (re-read and retry) |
| `415 Unsupported Media Type` | Missing or invalid `Content-Type: application/json` |
| `422 Unprocessable Entity` | Invalid UUID, missing or wrongly typed required field, or domain validation failure |
| `500 Internal Server Error` | Unexpected storage error |

> **Note:** Invalid lifecycle transitions return `400 Bad Request` to maintain API compatibility with [dddpy](https://github.com/iktakahiro/dddpy). In greenfield REST APIs, returning `409 Conflict` or `422 Unprocessable Entity` is another common convention when a request payload is well-formed but conflicts with the resource's current state.

## Adding Another Entity

Each layer keeps entity-specific code under its own sibling module (`todo`) alongside shared cross-entity modules (`domain::error`, `application::uow`, `infrastructure::sqlite`, `presentation::error`). To add a new entity (for example, `project`):

1. **Domain:** Add `crates/domain/src/project/` (and declare `pub mod project;` in `crates/domain/src/lib.rs`) with its entity, value objects, and `ProjectRepository` trait, reusing `domain::error::RepositoryError`.
2. **Application:** Add a `fn projects(&mut self) -> Box<dyn ProjectRepository + '_>` accessor to `UnitOfWork` in [`crates/application/src/uow.rs`](crates/application/src/uow.rs), then add 1-struct-1-method use cases under `crates/application/src/project/` (exposed via `crates/application/src/lib.rs`).
3. **Infrastructure:** Add a SQL migration in `crates/infrastructure/migrations/`, implement `SqliteProjectRepository` under `crates/infrastructure/src/project/`, and wire `projects()` in [`SqliteUnitOfWork`](crates/infrastructure/src/sqlite.rs).
4. **Presentation & Server:** Add `crates/presentation/src/project/` with `ProjectUseCases` and `router()`, then instantiate and `.merge(...)` it in [`crates/server/src/lib.rs`](crates/server/src/lib.rs) using the shared `Arc<dyn UnitOfWorkFactory>`.

## Development and Testing

### Running Checks and Tests

Run formatting checks, Clippy lints, unit tests across every layer, transactional SQLite concurrency tests, architecture boundary checks, and in-process HTTP integration tests:

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

Test coverage by layer:
- **`domain`**: Entity lifecycle transitions, identity equality, and Unicode character-length validation for value objects
- **`application`**: Use case behavior, default list limits, and rollback semantics against an in-memory `UnitOfWorkFactory`
- **`infrastructure`**: Optimistic locking, atomic commits, explicit and drop-time rollbacks, WAL `BEGIN IMMEDIATE` serialization, and `SQLITE_BUSY_SNAPSHOT` → `Conflict` mapping against SQLite
- **`presentation`**: Isolated handler error-mapping unit tests using single-use-case stubs
- **`server`**: Full in-process HTTP integration tests (including database reopen and concurrent WAL requests) and `cargo metadata` layer-boundary verification

All tests use temporary or in-memory SQLite databases and never modify your local `todos.db`.

### End-to-End HTTP Tests (Hurl)

The default integration test suite invokes the axum `Router` in-process. To verify the compiled `server` binary over a real TCP connection, [install Hurl](https://hurl.dev/docs/installation.html) (CI uses `8.0.1`) and run:

```sh
cargo test --locked -p server --test e2e -- --ignored --nocapture
```

This test starts the `server` binary on an ephemeral loopback port (`127.0.0.1:0`) with a temporary SQLite database, runs [`crates/server/tests/e2e/todos.hurl`](crates/server/tests/e2e/todos.hurl) (covering empty listing, creation, premature completion rejection, update, start, complete, listing, deletion, and 404 after deletion), and stops the server automatically on exit. The standard `cargo test --workspace --locked` command skips this test so Hurl is not required locally; CI runs it explicitly.

### Dependency Cooldown

As a lightweight supply-chain safeguard against newly published malicious crates, [`.cargo/config.toml`](.cargo/config.toml) sets `registry.global-min-publish-age = "7 days"` (stabilized in Cargo 1.100 / RFC 3923). Versions already pinned in `Cargo.lock` are unaffected, and older Cargo versions safely ignore the setting.

If you need to adopt an urgent security patch published within the 7-day window, override the check narrowly for that crate:

```sh
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update -p <crate> --precise <version>
```

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
