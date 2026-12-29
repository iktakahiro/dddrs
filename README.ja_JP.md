# dddrs

[![CI](https://github.com/iktakahiro/dddrs/actions/workflows/ci.yml/badge.svg)](https://github.com/iktakahiro/dddrs/actions/workflows/ci.yml)

[English](README.md) | 日本語

`dddrs` は、[axum](https://github.com/tokio-rs/axum) と [SQLx](https://github.com/launchbadge/sqlx)（SQLite）を用いて、**Rust によるドメイン駆動設計（DDD）およびオニオンアーキテクチャ**を実践的に示す実装サンプル兼・各レイヤー設計ガイドです。

本リポジトリは、以下の姉妹リポジトリの Rust 版にあたります。
- Python 版: [dddpy](https://github.com/iktakahiro/dddpy)
- Go 版: [oniongo](https://github.com/iktakahiro/oniongo)

### このリポジトリの対象読者

- 単一ファイルの入門サンプルから一歩進み、複数クレート構成で DDD とオニオンアーキテクチャを実装する具体例を学びたい Rust 開発者の方
- [dddpy](https://github.com/iktakahiro/dddpy) や [oniongo](https://github.com/iktakahiro/oniongo) をご存じで、同じ Todo API が Rust らしくどのように表現されるかを比較したい方
- 複数エンティティやトランザクションを伴うユースケースへ拡張しやすいワークスペース構成のベースを探しているチームの方

### 主な特徴

- **型で守る不変条件:** 代数的データ型（ADT）の `TodoState` と検証済み newtype の値オブジェクトにより、不正な状態そのものを型レベルで表現できないようにしています（[Domain 層](#1-domain-層cratesdomain)）。
- **クレート分割と CI で守る層境界:** オニオンアーキテクチャの各層を独立した Cargo クレートに分離し、CI 上の `cargo metadata` テストで依存方向とフレームワークの隔離を検証しています（[クレート境界と CI による依存チェック](#クレート境界と-ci-による依存チェック)）。
- **Python 版（`dddpy`）との設計比較:** 同じ Todo API を題材に、言語特性に応じた設計の違いを一覧で整理しています（[`dddpy` との設計比較](#dddpy-との設計比較)）。

> **ご注意:** 本リポジトリはアーキテクチャ設計の基礎を示すリファレンスサンプルです。認証・認可・レート制限・本番向けのロギングや監視機能は意図的に省略しています。実サービスへ応用する際は、これらの仕組みを適切に追加してください。

## 目次

- [技術スタック](#技術スタック)
- [クイックスタート](#クイックスタート)
- [アーキテクチャ概要](#アーキテクチャ概要)
- [レイヤー別設計ガイド](#レイヤー別設計ガイド)
- [`dddpy` との設計比較](#dddpy-との設計比較)
- [API リファレンス](#api-リファレンス)
- [別のエンティティを追加する手順](#別のエンティティを追加する手順)
- [開発とテスト](#開発とテスト)
- [ライセンス](#ライセンス)

## 技術スタック

- **言語:** Rust（Edition 2024 / Rust 1.101 以上）
- **Web フレームワーク:** [axum](https://github.com/tokio-rs/axum) 0.8 + [Tokio](https://tokio.rs/) 1
- **データベース:** [SQLx](https://github.com/launchbadge/sqlx) 0.9 + SQLite（`libsqlite3-sys` による同梱ビルド・組み込みマイグレーション対応）
- **エラーハンドリング:** [thiserror](https://github.com/dtolnay/thiserror) 2
- **日時・ID:** [chrono](https://github.com/chronotope/chrono) 0.4、[uuid](https://github.com/uuid-rs/uuid) 1
- **E2E テスト（任意）:** [Hurl](https://hurl.dev/)

## クイックスタート

### 前提条件

- **Rust 1.101 以上**（[rustup](https://rustup.rs/) で導入・更新できます）。SQLx 0.9 には Rust 1.94 以上が必要です。今回の更新にあわせて、ワークスペースの最低サポートバージョンを更新時点の最新安定版である Rust 1.101 に引き上げました。CI では 1.101.0 で検証しています。
- **C コンパイラ**（`libsqlite3-sys` が SQLite を同梱ビルドするために必要です。外部の SQLite サーバーや `sqlx-cli` のインストールは不要です）
- `curl` および `jq`（任意。以下の動作確認コマンドで使用します）

### サーバーの起動

リポジトリのルートディレクトリで `server` バイナリを起動します。

```sh
cargo run --locked -p server
```

`--locked` を付けることで、リポジトリにコミット済みの `Cargo.lock` に厳密に従って依存関係を解決します。起動するとカレントディレクトリに `todos.db` が自動作成され（未作成の場合）、SQL マイグレーションが適用されたうえで HTTP リクエストの待ち受けが始まります。データベースの接続先や待受アドレスは、以下の環境変数で変更できます。

| 環境変数 | デフォルト値 | 説明 |
| --- | --- | --- |
| `DATABASE_URL` | `sqlite://todos.db` | SQLite の接続 URL |
| `BIND_ADDR` | `127.0.0.1:3000` | 待受アドレスとポート |

### API の動作確認

このサンプルにおける中核のドメインルールは、**「未開始の Todo は完了できない」**という状態遷移ルールです。

別のターミナルを開き、`curl` で一連のライフサイクルを確認できます。

```sh
BASE_URL=http://127.0.0.1:3000

# 1. Todo を作成する
TODO_ID=$(curl -fsS -X POST "$BASE_URL/todos" \
  -H 'Content-Type: application/json' \
  -d '{"title":"夕飯の買い物","description":"野菜を買う"}' \
  | jq -r .id)

# 2. 未開始のまま完了しようとすると 400 Bad Request になる
curl -sS -i -X PATCH "$BASE_URL/todos/$TODO_ID/complete"

# 3. 開始 → 完了
curl -fsS -X PATCH "$BASE_URL/todos/$TODO_ID/start" | jq
curl -fsS -X PATCH "$BASE_URL/todos/$TODO_ID/complete" | jq

# 4. 取得・削除
curl -fsS "$BASE_URL/todos/$TODO_ID" | jq
curl -fsS -i -X DELETE "$BASE_URL/todos/$TODO_ID"
```

手順 1 では、`201 Created` とともに次のような JSON レスポンスが返ります。

```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "title": "夕飯の買い物",
  "description": "野菜を買う",
  "status": "not_started",
  "created_at": 1735689600000,
  "updated_at": 1735689600000,
  "completed_at": null
}
```

手順 2 では不正な状態遷移が拒否され、保存済みの状態を変更せずに `400 Bad Request`（`{"detail":"Todo has not been started"}`）が返ります。続く手順 3・4 では、`in_progress` → `completed` への遷移、最新状態の取得、および削除（`204 No Content`）を確認できます。

## アーキテクチャ概要

本ワークスペースでは、**オニオンアーキテクチャ**の各層を独立した Cargo クレートに対応させています。コンパイル時の依存方向は常に内側の `domain` へ向かうため、ビジネスロジックを Web フレームワークやデータベースから明確に切り離せます。

```mermaid
flowchart TD
    server["server（Composition Root / DI 配線）"]
    presentation["presentation（HTTP / axum）"]
    infrastructure["infrastructure（SQLite / SQLx / UoW）"]
    application["application（ユースケース / Unit of Work ポート）"]
    domain["domain（エンティティ・値オブジェクト・リポジトリポート）"]

    server --> presentation
    server --> application
    server --> infrastructure
    presentation --> application
    presentation --> domain
    infrastructure --> application
    infrastructure --> domain
    application --> domain
```

### ワークスペース構成

各層ではエンティティ固有のモジュール（`todo`）と、エンティティ横断の共通モジュール（`domain::error`、`application::uow`、`infrastructure::sqlite`、`presentation::error`）を分けて配置しています。以下のツリーでは、モジュール宣言用のファイル（`lib.rs`、`todo.rs`、`build.rs`）を省略しています。

```text
crates/
├── domain/                       # 純粋なビジネスルール（axum / sqlx / serde 非依存）
│   └── src/
│       ├── error.rs              # エンティティ横断の RepositoryError
│       └── todo/
│           ├── entity.rs         # Todo 集約、TodoState ADT、TransitionError
│           ├── values.rs         # TodoId、Title、Description、ValidationError
│           └── repository.rs     # TodoRepository trait と Snapshot
├── application/                  # 単一責任のユースケース & トランザクションポート
│   └── src/
│       ├── uow.rs                # UnitOfWork / UnitOfWorkFactory trait
│       └── todo/                 # 1 ユースケース = 1 構造体・1 execute() メソッド
│           ├── error.rs          # UseCaseError（RepositoryError を Presentation 層から隠蔽）
│           ├── create_todo.rs
│           ├── find_todo_by_id.rs
│           ├── find_todos.rs
│           ├── update_todo.rs
│           ├── start_todo.rs
│           ├── complete_todo.rs
│           ├── delete_todo.rs
│           └── tests.rs          # インメモリ UnitOfWorkFactory による単体テスト
├── infrastructure/               # SQLx SQLite プール、Unit of Work、リポジトリ、マイグレーション
│   ├── migrations/
│   │   └── 0001_todos.sql        # テーブル定義、status/completed_at の CHECK 制約、インデックス
│   ├── src/
│   │   ├── sqlite.rs             # 接続設定（WAL / foreign_keys）& SqliteUnitOfWorkFactory
│   │   └── todo/
│   │       ├── repository.rs     # トランザクションに紐づく SqliteTodoRepository
│   │       └── row.rs            # TodoRow からドメイン Snapshot への再構築
│   └── tests/
│       └── concurrency.rs        # 楽観ロック、ロールバック、WAL 並行書込テスト
├── presentation/                 # axum ルーター、ハンドラ、Extractor、スキーマ、エラー変換
│   └── src/
│       ├── error.rs              # 共通 ApiError（JSON {"detail": ...}）
│       └── todo/
│           ├── handlers.rs       # TodoUseCases + FromRef によるハンドラ単位の注入
│           ├── extract.rs        # TodoPath / TodoInput Extractor
│           ├── schema.rs         # TodoResponse シリアライズ
│           └── error.rs          # UseCaseError / ValidationError → HTTP ステータス変換
└── server/                       # Composition Root、バイナリ起動、統合テスト・E2E テスト
    ├── src/
    │   ├── lib.rs                # build_router() / build_sqlite_app()
    │   └── main.rs
    └── tests/
        ├── http.rs               # インプロセス HTTP 統合テスト
        ├── layers.rs             # cargo metadata による依存方向検証テスト
        ├── e2e.rs                # 実サーバー起動 Hurl ランナー
        └── e2e/todos.hurl        # HTTP E2E シナリオ
```

### クレート境界と CI による依存チェック

層ごとにクレートを分割することで、未宣言クレートの参照や循環依存をコンパイル時に防げます。さらに [`crates/server/tests/layers.rs`](crates/server/tests/layers.rs) が `cargo test` および CI 上で `cargo metadata` を解析し、ワークスペース内の依存方向とフレームワークの隔離を自動検証しています。

| クレート | `layers.rs` で許可されているワークスペース内依存 |
| --- | --- |
| `domain` | なし |
| `application` | `domain` |
| `infrastructure` | `application`、`domain` |
| `presentation` | `application`、`domain` |
| `server` | `presentation`、`application`、`infrastructure`、`domain`（現在 `Cargo.toml` で参照しているのは先頭 3 つです） |

あわせて `layers.rs` では、すべての依存区分を対象に「`axum` は `presentation` と `server` のみ」「`sqlx` は `infrastructure` のみ」という制約も検査しています。また設計方針として、`serde` も `domain` と `application` には導入していません。

### リクエスト処理の流れ（`PATCH /todos/{id}/start`）

コンパイル時の依存関係は常に**内側**を向きますが、実行時の処理は**外側から内側へ渡り、結果が外側へ返る**流れになります。

1. **Presentation 層**（[`handlers.rs`](crates/presentation/src/todo/handlers.rs)・[`extract.rs`](crates/presentation/src/todo/extract.rs)）: パスパラメータ `{id}` を検証して `TodoId` へ変換し、axum の `FromRef` を通じて `Arc<dyn StartTodoUseCase>` のみを受け取ります。
2. **Application 層**（[`start_todo.rs`](crates/application/src/todo/start_todo.rs)・[`uow.rs`](crates/application/src/uow.rs)）: `UnitOfWorkFactory::begin()` で書き込みトランザクションを開始し、`Snapshot` を読み出して `Todo::start()` を実行します。その後、楽観ロック付きで更新を保存し、成功時にコミット（失敗時はロールバック）します。
3. **Domain 層**（[`entity.rs`](crates/domain/src/todo/entity.rs)）: `NotStarted -> InProgress` の遷移ルールを検証し、すでに開始済みまたは完了済みの場合は `TransitionError` を返します。
4. **Infrastructure 層**（[`sqlite.rs`](crates/infrastructure/src/sqlite.rs)・[`repository.rs`](crates/infrastructure/src/todo/repository.rs)）: 有効な SQLite の `BEGIN IMMEDIATE` トランザクション上でクエリを実行し、`WHERE id = ? AND version = ?` によって並行更新の競合を検知します。
5. **Server 層**（[`lib.rs`](crates/server/src/lib.rs)）: Composition Root（依存性注入の配線を一箇所で行う起点）として機能し、起動時に一度だけ `SqliteUnitOfWorkFactory` を各ユースケースへ配線します。

## レイヤー別設計ガイド

ここでは、各レイヤーが**何を担うべきで、何を担うべきでないか**を整理し、リポジトリ内の実際のコードとともに解説します。

### 責務の早見表

| レイヤー | 担うべき責務（Do） | 避けるべきこと（Don't） |
| --- | --- | --- |
| **Domain 層**（`crates/domain`） | エンティティ・値オブジェクト・不変条件・ドメインエラー・リポジトリ trait の定義 | HTTP・JSON/`serde`・SQL/`sqlx`・トランザクション制御への依存 |
| **Application 層**（`crates/application`） | 1 構造体・1 `execute` メソッドのユースケース編成、`UnitOfWork` によるトランザクション境界管理、永続化エラーの抽象化 | エンティティ固有ルールの重複実装、SQL 記述、HTTP ステータス返却、無関係な操作をまとめた巨大な Service 化 |
| **Infrastructure 層**（`crates/infrastructure`） | `UnitOfWork`・リポジトリ trait の実装、DB 接続設定・マイグレーション管理、行データ ↔ ドメインモデルの相互変換 | 状態遷移などの業務判断、アプリ固有の上限値（`LIMIT 20` 等）の直書き、HTTP 処理、`sqlx` 型の外部流出 |
| **Presentation 層**（`crates/presentation`） | HTTP ルーティング、入力の抽出・検証、ハンドラ単位での単一ユースケース呼び出し、レスポンス JSON 変換・HTTP エラー変換 | リポジトリや DB の直接操作、トランザクション管理、業務ルール実装、`RepositoryError` の直接参照、具象 `*Impl` の生成 |
| **Server 層**（`crates/server`） | 環境変数の読み込み、具象実装の DI 配線、ルーター統合、サーバー起動 | ビジネスロジックの記述、`sqlx` への直接依存、HTTP ハンドラや DTO の定義 |

---

### 1. Domain 層（`crates/domain`）

オニオンの中心に位置する層です。Web フレームワークやデータベースを一切意識せず、純粋な Rust の型だけでビジネスモデルと業務ルールを表現します。

#### このレイヤーが担うべきこと
- 非公開フィールドと振る舞いメソッドによって不変条件を守る**集約・エンティティ**を定義します。
- Rust の**代数的データ型（データを持つ enum）**を活用し、不正な状態をコンパイル時に表現できないようにします。
- プリミティブ型の取り違えを防ぐため、生成時の検証を備えた newtype として**値オブジェクト**を定義します（`TryFrom` / `FromStr` / `from_optional`）。
- 永続化の抽象ポート（**リポジトリ trait**）と、ドメイン固有のエラー型（`TransitionError`、`ValidationError`、`RepositoryError`）を定義します。
- 日時や状態はシリアライズ用の文字列や整数ではなく、ドメインの型（`DateTime<Utc>`、`TodoState`）で保持します。

#### このレイヤーで避けるべきこと
- `axum`・`sqlx`・`serde` を導入しません（エンティティに `#[derive(Serialize, Deserialize)]` や `#[derive(sqlx::FromRow)]` を付与しません）。
- DB のカラム文字列や JSON 表現（`"not_started"` など）をエンティティのメソッドから返しません。
- データベースのトランザクション開始・コミット・ロールバックを行いません。
- 不変条件を迂回して書き換えられる `pub` フィールドを公開しません。

#### コード実例

**エンティティと ADT による状態表現（[`crates/domain/src/todo/entity.rs`](crates/domain/src/todo/entity.rs)）:**

`completed_at` を `TodoState::Completed` バリアントの内部にのみ持たせることで、「未完了なのに完了時刻がある」「完了済みなのに完了時刻がない」という矛盾を型レベルで防いでいます。なお、`start()` や `complete()` は内部で `start_at(Utc::now())` や `complete_at(Utc::now())` を呼んでおり、単体テストでは任意の時刻を渡して決定的に検証できます。`PartialEq` は DDD のエンティティ同一性に従い、`id` のみで比較します。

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

**値オブジェクト（[`crates/domain/src/todo/values.rs`](crates/domain/src/todo/values.rs)）:**

文字数制限や空文字の正規化を HTTP ハンドラへ散らさず、値オブジェクトのコンストラクタに閉じ込めています。文字数は UTF-8 バイト数ではなく Unicode 文字数（`chars().count()`）で判定します。また、`Description::from_optional` で `Some("")` を `None` に正規化することで、「説明なし」の表現が一意になります。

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

**リポジトリポートと共通エラー（[`crates/domain/src/todo/repository.rs`](crates/domain/src/todo/repository.rs)・[`crates/domain/src/error.rs`](crates/domain/src/error.rs)）:**

依存性逆転の原則に従い、リポジトリ trait は Domain 層で定義し、Infrastructure 層で実装します。各メソッドが `&mut self` を取る設計にしているため、インフラ側は内部ロックを増やすことなく有効な DB トランザクションを直接操作できます。`RepositoryError` は `domain::error` に配置し、他のエンティティからも再利用できるようにしています。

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

> **設計メモ — `Snapshot` に `version` を含めている理由:**
>
> 楽観ロック用のバージョン番号は本来永続化側の関心ごとです。集約の内部にバージョンを持たせる方法や、`UnitOfWork` 実装の内部（Identity Map 等）でバージョンを保持して Domain 層から完全に隠す設計も選択肢として成り立ちます。
>
> 本サンプルでは、`Todo` 集約そのものに DB 都合のフィールドを混ぜないことと、`UnitOfWork` をステートレスで追いやすく保つことを優先し、リポジトリポート上で `Snapshot { todo, version }` として明示的に受け渡すトレードオフを選んでいます。

---

### 2. Application 層（`crates/application`）

ドメインオブジェクトと永続化ポートを協調させ、ユーザー起点の具体的な操作（ユースケース）を実行する層です。

#### このレイヤーが担うべきこと
- **1 構造体・1 `execute` メソッド**の原則に従い、ユースケースごとにファイル・trait ポート・実装構造体を分割します。
- `UnitOfWork` と `UnitOfWorkFactory` を通じて**トランザクション境界を管理**し、成功時に `commit`、失敗時に `rollback` を行います。
- 一覧取得の上限件数（`DEFAULT_LIST_LIMIT = 20`）のような、アプリケーション固有のポリシーやデフォルト値を保持します。
- 低レベルの `RepositoryError` を `UseCaseError` へ変換し、Presentation 層を永続化の内部事情から隔離します。
- 実 DB を使わないインメモリ `UnitOfWorkFactory` を用いて、ユースケースの挙動とロールバック処理を高速に単体テストします。

#### このレイヤーで避けるべきこと
- エンティティの業務ルールを重複実装しません（たとえばユースケース内で `todo.state() == TodoState::NotStarted` を判定するのではなく、`todo.complete()` へ委譲します）。
- `infrastructure`・`presentation`・`sqlx`・`axum` に依存しません。
- 無関係な CRUD 操作を 1 つの巨大な `TodoService` へ詰め込みません（複数エンティティにまたがる操作が増えた際に責務が曖昧になりやすいためです）。
- HTTP ステータスコードや JSON 用の DTO を返しません。

#### コード実例

**Unit of Work ポート（[`crates/application/src/uow.rs`](crates/application/src/uow.rs)）:**

トランザクション制御は Domain 層ではなく Application 層の責務です。書き込み用の `begin()` と読み取り用の `begin_read()` を分けているため、SQLite WAL のようなバックエンドでは読み取り処理が不要な書き込みロック競合を避けられます。別のエンティティ（例: `Project`）を追加する際は、ここにリポジトリアクセサを 1 つ足すだけで複数集約をまたいだ原子的更新が可能になります。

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

**単一責任のユースケース（[`crates/application/src/todo/create_todo.rs`](crates/application/src/todo/create_todo.rs)）:**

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

**共通トランザクションヘルパーと状態遷移ユースケース（[`crates/application/src/todo.rs`](crates/application/src/todo.rs)・[`crates/application/src/todo/start_todo.rs`](crates/application/src/todo/start_todo.rs)）:**

「読み込み → ドメイン操作 → 楽観ロック付き更新 → コミット／ロールバック」という共通の流れは `application::todo` 内の非公開ヘルパーに集約しており、各ユースケース実装を簡潔に保っています。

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

**エラーの抽象化（[`crates/application/src/todo/error.rs`](crates/application/src/todo/error.rs)）:**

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

> **設計メモ — ユースケースの trait 化、`Arc<dyn ...>`、`#[async_trait]` のトレードオフ:**
>
> 本サンプルでは `dddpy` や `oniongo` と設計を揃え、Presentation 層の単体テストで単一ユースケースだけをスタブ差し替えできるよう、`*UseCase` trait と `*UseCaseImpl` 構造体を対で定義しています。
>
> Rust では trait 内の素の `async fn` 自体は安定化していますが、`Arc<dyn ...UseCase>` や `Box<dyn UnitOfWork>`、`Box<dyn TodoRepository>` のように trait オブジェクト（動的ディスパッチ）として扱うには現時点で dyn-compatibility が求められます。そのため、返り値の `Future` を `Box` 化する `#[async_trait]` を採用しています。ボイラープレートや動的ディスパッチを抑えたい実務案件では、1 構造体・1 `execute` メソッドの分割を保ったままユースケース側を具象構造体とし、`UnitOfWork` とリポジトリの境界だけを trait にする構成も有力な選択肢です。

---

### 3. Infrastructure 層（`crates/infrastructure`）

Domain 層と Application 層で定義されたポート（trait）に対し、具体的な外部技術（本サンプルでは SQLx + SQLite）による実装を提供する層です。

#### このレイヤーが担うべきこと
- `UnitOfWorkFactory`・`UnitOfWork`・リポジトリ trait（`TodoRepository`）を実装します。
- DB 接続設定（`foreign_keys`、WAL モード、`busy_timeout`）と SQL マイグレーション（[`migrations/0001_todos.sql`](crates/infrastructure/migrations/0001_todos.sql) 内の `CHECK` 制約を含む）を管理します。
- DB の行データ（`TodoRow`、ステータス文字列、ミリ秒整数）とドメインモデル（`Todo::reconstitute`、`TodoState`、`DateTime<Utc>`）を相互変換します。
- 永続化固有の堅牢性（`SELECT *` を避けた明示的なカラム列挙、`LIMIT ?` のパラメータ化、`WHERE id = ? AND version = ?` による楽観ロック）を担保します。
- `sqlx::Error` を境界で `RepositoryError` へ変換し、SQLite のロック競合（`SQLITE_BUSY` / `SQLITE_BUSY_SNAPSHOT`）を内部エラーではなく `RepositoryError::Conflict` として扱います。

#### このレイヤーで避けるべきこと
- 状態遷移の可否など、業務ルールの判断を行いません。
- アプリケーション要件の上限件数（`LIMIT 20` など）を SQL に直書きせず、ユースケースから引数で受け取ります。
- `TodoRow` や `sqlx::Error`、生の `Transaction` 型を内側の層や Presentation 層へ露出しません。
- `presentation` や `axum` に依存しません。

#### コード実例

**SQLite 接続設定と Unit of Work 実装（[`crates/infrastructure/src/sqlite.rs`](crates/infrastructure/src/sqlite.rs)）:**

書き込みトランザクションでは `BEGIN IMMEDIATE` を用いることで、並行な読み込み後の更新が即座に `SQLITE_BUSY_SNAPSHOT` で失敗するのではなく、`busy_timeout` の範囲で待機して直列化されるようにしています。一方、読み取り専用のユースケースでは `begin_read()` が遅延トランザクションを開始するため、読み込み同士が書き込みロックを奪い合いません。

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

**トランザクションに紐づくリポジトリと楽観ロック（[`crates/infrastructure/src/todo/repository.rs`](crates/infrastructure/src/todo/repository.rs)）:**

`TodoState` から DB カラム文字列への変換を Infrastructure 層に閉じ込めているため、保存形式を変更しても Domain 層へ影響しません。

2 つの読み取りメソッドでは、共通の `SELECT` 文に `QueryBuilder` で固定の SQL 句を追加し、ID や取得件数の上限は `push_bind` で個別にバインドします。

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

**行データからドメインモデルへの再構築（[`crates/infrastructure/src/todo/row.rs`](crates/infrastructure/src/todo/row.rs)）:**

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

### 4. Presentation 層（`crates/presentation`）

HTTP（axum のリクエスト、JSON ペイロード、ステータスコード）と Application 層のユースケースポートを橋渡しする層です。

#### このレイヤーが担うべきこと
- `axum::Router` を用いて HTTP ルーティングとハンドラを定義します。
- カスタム Extractor（`TodoPath`、`TodoInput`）でパスパラメータや JSON ボディを解析・検証し、ドメインの値オブジェクトへ変換します。
- axum の `FromRef` を活用し、各ハンドラが**自身が呼び出す単一のユースケース trait だけ**を受け取るようにします。
- API レスポンス用 DTO（`TodoResponse`）のシリアライズ（ミリ秒時刻やステータス文字列）と、`UseCaseError` / `ValidationError` から HTTP ステータスコードへの変換を担います。

#### このレイヤーで避けるべきこと
- `infrastructure`・`sqlx`・具象の `*UseCaseImpl` 構造体を import しません。
- トランザクションを開始したり、リポジトリを直接呼び出したりしません。
- 状態遷移ルールを実装したり、ドメインの正規化ルールを重複して書いたりしません（空文字の扱いは `Description::from_optional` へ委譲します）。
- `domain::error::RepositoryError` を直接マッチせず、`UseCaseError` と `ValidationError` のみを扱います。

#### コード実例

**カスタム Extractor（[`crates/presentation/src/todo/extract.rs`](crates/presentation/src/todo/extract.rs)）:**

入力のパースと値オブジェクトの生成を Extractor へ寄せることで、ハンドラにはすでに検証済みの `TodoId`・`Title`・`Option<Description>` が渡されます。そのため、ハンドラ本体はユースケースの呼び出しとレスポンス変換だけに集中できます。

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

**`FromRef` によるハンドラ単位の単一ユースケース注入（[`crates/presentation/src/todo/handlers.rs`](crates/presentation/src/todo/handlers.rs)）:**

各ハンドラは自分の `Arc<dyn ...UseCase>` しか受け取れないため、`start` ハンドラから誤って `delete` を呼ぶといった不要な結合が起きません。単体テストでも 7 つすべてのユースケースをモックする必要がなく、1 つのスタブだけでハンドラを検証できます。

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
// （残り 6 つのユースケースについても同様に FromRef を実装）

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

**レスポンス変換と HTTP エラーマッピング（[`crates/presentation/src/todo/schema.rs`](crates/presentation/src/todo/schema.rs)・[`crates/presentation/src/todo/error.rs`](crates/presentation/src/todo/error.rs)）:**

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

### 5. Server 層 / Composition Root（`crates/server`）

最も外側に位置する実行可能クレートであり、`infrastructure`・`application`・`presentation` の具象実装をまとめて配線してよい**唯一の場所**です。

#### このレイヤーが担うべきこと
- 環境変数（`DATABASE_URL`、`BIND_ADDR`）から実行時設定を読み込みます。
- 具象アダプタ（`SqliteUnitOfWorkFactory`）や各 `*UseCaseImpl` を一度だけ生成し、`build_router` / `build_sqlite_app` でルーターへ配線します。
- `src/main.rs` と HTTP 統合テスト（`tests/http.rs`）で同一の配線関数を共有し、本番とテストの DI 構成が乖離しないようにします。
- レイヤー横断の検証テスト（インプロセス HTTP 統合テスト、Hurl による E2E テスト、`cargo metadata` による依存方向テスト `tests/layers.rs`）を配置します。

#### このレイヤーで避けるべきこと
- ドメインルール・SQL クエリ・HTTP ハンドラをここに記述しません。
- `sqlx` へ直接依存しません（`tests/layers.rs` によって自動検査されています）。

#### コード実例

**Composition Root（[`crates/server/src/lib.rs`](crates/server/src/lib.rs)）:**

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

## `dddpy` との設計比較

どちらのリポジトリも同じ Todo API とオニオンアーキテクチャを題材にしており、それぞれの言語特性に合わせて設計を最適化しています。

| 観点 | `dddpy`（Python） | `dddrs`（Rust） |
| --- | --- | --- |
| 層の境界 | パッケージ構成と規約で維持 | クレート分割 + CI の `cargo metadata` 依存方向検査 |
| 値オブジェクト | `@dataclass(frozen=True)` | 非公開フィールドの newtype（`TryFrom` / `FromStr`） |
| 状態遷移と不変条件 | `TodoStatus` に対する実行時チェック | `TodoState` ADT（`Completed { completed_at }`） |
| ユースケース | 1 クラス・1 `execute` メソッド + `Protocol` | 1 構造体・1 `execute` メソッド + `trait` |
| トランザクション管理 | リクエスト単位の SQLAlchemy `Session` | 明示的な `UnitOfWork` / `UnitOfWorkFactory` + 楽観ロック |
| DI 配線 | FastAPI `Depends` | `FromRef` + `server::build_router` の Composition Root |

## API リファレンス

### エンドポイント一覧

| メソッド | パス | 処理内容 | 成功ステータス |
| --- | --- | --- | --- |
| `POST` | `/todos` | Todo の新規作成 | `201 Created` |
| `GET` | `/todos` | 最新 20 件の一覧取得（作成日時の降順） | `200 OK` |
| `GET` | `/todos/{id}` | 指定 ID の Todo 取得 | `200 OK` |
| `PUT` | `/todos/{id}` | `title` と `description` の置換 | `200 OK` |
| `PATCH` | `/todos/{id}/start` | `not_started` → `in_progress` への遷移 | `200 OK` |
| `PATCH` | `/todos/{id}/complete` | `in_progress` → `completed` への遷移 | `200 OK` |
| `DELETE` | `/todos/{id}` | Todo の削除 | `204 No Content` |

### フィールド仕様

- `title`: `POST` および `PUT` のリクエストボディで必須です。1〜100 文字（UTF-8 バイト数ではなく Unicode 文字数）で指定します。
- `description`: 任意項目です。最大 1,000 Unicode 文字まで指定できます。フィールドを省略するか、`null` または空文字 `""` を送信すると説明をクリアします。レスポンスでは説明が未設定の場合、空文字 `""` として返されます。
- `created_at` / `updated_at` / `completed_at`: Unix エポックからのミリ秒整数です（未完了の `completed_at` は `null` になります）。

### エラーレスポンス

Todo エンドポイントで発生したエラー（リクエスト抽出、バリデーション、ユースケースエラー）は、いずれも `{"detail": "<メッセージ>"}` 形式の JSON を返します。

| ステータス | 発生条件 |
| --- | --- |
| `400 Bad Request` | 不正な状態遷移、または JSON の構文エラー |
| `404 Not Found` | 対象の Todo が存在しない |
| `409 Conflict` | 並行更新による競合または SQLite のロック競合（最新状態を再取得してリトライが必要） |
| `415 Unsupported Media Type` | `Content-Type: application/json` の欠落または不正 |
| `422 Unprocessable Entity` | UUID 形式の不正、必須フィールドの欠落・型不一致、またはドメイン検証エラー |
| `500 Internal Server Error` | 予期しないストレージエラー |

> **補足:** 不正な状態遷移に対して `400 Bad Request` を返しているのは、[dddpy](https://github.com/iktakahiro/dddpy) と API 仕様を揃えるためです。新規に設計する REST API では、リクエスト形式自体は正当でリソースの現在状態と矛盾するケースとして `409 Conflict` や `422 Unprocessable Entity` を返す流派も一般的です。

## 別のエンティティを追加する手順

各層ではエンティティごとのモジュール（`todo`）と、エンティティ横断の共通モジュール（`domain::error`、`application::uow`、`infrastructure::sqlite`、`presentation::error`）を分けて配置しています。たとえば `project` エンティティを追加する場合は、次の手順で拡張できます。

1. **Domain 層:** `crates/domain/src/project/` を追加し（`crates/domain/src/lib.rs` で `pub mod project;` を公開）、エンティティ・値オブジェクト・`ProjectRepository` trait を定義します（`domain::error::RepositoryError` を再利用します）。
2. **Application 層:** [`crates/application/src/uow.rs`](crates/application/src/uow.rs) の `UnitOfWork` に `fn projects(&mut self) -> Box<dyn ProjectRepository + '_>` を追加し、`crates/application/src/project/` に 1 構造体・1 `execute` メソッドのユースケースを配置します（`crates/application/src/lib.rs` で公開します）。
3. **Infrastructure 層:** `crates/infrastructure/migrations/` にマイグレーション SQL を追加し、`crates/infrastructure/src/project/` に `SqliteProjectRepository` を実装して [`SqliteUnitOfWork`](crates/infrastructure/src/sqlite.rs) へ接続します。
4. **Presentation 層 & Server 層:** `crates/presentation/src/project/` に `ProjectUseCases` と `router()` を用意し、[`crates/server/src/lib.rs`](crates/server/src/lib.rs) で共通の `Arc<dyn UnitOfWorkFactory>` を渡して `.merge(...)` でルーターへ統合します。

## 開発とテスト

### チェックとテストの実行

フォーマット検査、Clippy、各層の単体テスト、SQLite トランザクションの並行性テスト、依存方向テスト、およびインプロセス HTTP 統合テストを次のコマンドで実行できます。

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
```

各層のテスト内容は以下のとおりです。
- **`domain`**: ライフサイクル状態遷移、エンティティ同一性、値オブジェクトの Unicode 文字数バリデーション
- **`application`**: インメモリ `UnitOfWorkFactory` を用いた全ユースケースの挙動、一覧取得の上限件数、ロールバックの検証
- **`infrastructure`**: SQLite 上での楽観ロック、原子的コミット、明示的ロールバックおよび Drop 時ロールバック、WAL `BEGIN IMMEDIATE` の直列化、`SQLITE_BUSY_SNAPSHOT` → `Conflict` 変換の検証
- **`presentation`**: 単一ユースケースのスタブを用いたハンドラのエラーマッピング単体テスト
- **`server`**: DB 再オープンや WAL 並行リクエストを含むインプロセス HTTP 統合テスト、および `cargo metadata` による層間依存テスト

すべてのテストは一時 DB またはインメモリ SQLite を使用するため、ローカルの `todos.db` には影響しません。

### HTTP E2E テスト（Hurl）

通常の統合テストは同一プロセス内で axum の `Router` を直接呼び出します。ビルド済みバイナリに対して実際の TCP 接続でリクエストを送って検証したい場合は、[Hurl をインストール](https://hurl.dev/docs/installation.html)（CI では `8.0.1` を使用）したうえで次を実行します。

```sh
cargo test --locked -p server --test e2e -- --ignored --nocapture
```

実行すると、一時 SQLite データベースと空いているループバックポート（`127.0.0.1:0`）で `server` バイナリを起動し、[`crates/server/tests/e2e/todos.hurl`](crates/server/tests/e2e/todos.hurl) のシナリオ（初期空一覧・作成・未開始完了の拒否・更新・開始・完了・一覧・削除・削除後の 404）を検証したあと、終了時にサーバーを自動停止します。通常の `cargo test --workspace --locked` ではこのテストをスキップするためローカル環境での Hurl 導入は任意であり、CI で明示的に実行されます。

### 依存関係のクールダウン設定

公開直後の悪意あるクレートを取り込むリスクを軽減するため、[`.cargo/config.toml`](.cargo/config.toml) に `registry.global-min-publish-age = "7 days"`（Cargo 1.100 / RFC 3923 で安定化）を設定しています。すでに `Cargo.lock` に固定済みのバージョンは影響を受けず、Cargo 1.100 未満の環境でも未知キーとして安全に無視されます。

緊急のセキュリティパッチなど、公開から 7 日未満のバージョンを意図的に適用したい場合は、対象クレートを絞って次のように上書き実行してください。

```sh
CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow cargo update -p <crate> --precise <version>
```

## ライセンス

このプロジェクトは MIT ライセンスのもとで公開されています。詳細は [LICENSE](LICENSE) を参照してください。
