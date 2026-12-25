# Architecture Decision Records

---

## ADR-001: Storage engine — SQLite over SurrealDB

**Date**: 2026-04-26 | **Status**: Accepted

**Context**: Need an embedded database supporting event storage, full-text search, and vector similarity search. The predecessor project (kiro-graph) used SurrealDB embedded with RocksDB.

**Alternatives considered**:

| Option | Problem |
|--------|---------|
| SurrealDB embedded | BSL 1.1 license restricts Database-Service use; 30–50MB binary overhead; minutes-long compile times; RocksDB directory complexity |
| ArangoDB | No first-party Rust driver; requires a separate server process |
| CozoDB | MPL 2.0, Rust-native, graph + vector — but Datalog query language has a steep learning curve; development slowing since Dec 2023 |
| SQLite + FTS5 + sqlite-vec | Public domain; single-file; battle-tested; ~2MB binary overhead; seconds to compile; ACID |

**Decision**: SQLite. Agent memory access patterns don't require native graph traversal — SQLite covers relational, JSON, FTS, and vector search with extensions. Simplicity, licensing, and maturity are decisive.

**Consequence**: Graph relationships use an edges table + recursive CTEs instead of native arrow syntax. Acceptable tradeoff.

---

## ADR-002: Language — Rust

**Date**: 2026-04-26 | **Status**: Accepted (carried from kiro-graph)

Single compiled binary, no runtime deps, `rmcp` is the official Rust MCP SDK, `rusqlite` is mature.

---

## ADR-003: Multi-store — Separate SQLite files

**Date**: 2026-04-26 | **Status**: Accepted

Each memory store is a separate `.db` file under `~/.local-memory-mcp/`. Full isolation, portable, independently backupable and deletable. One store is active at a time; switching closes the current connection and opens the new one.

---

## ADR-004: MCP transport — stdio

**Date**: 2026-04-26 | **Status**: Accepted (carried from kiro-graph)

stdio is Kiro's native MCP transport. The binary is launched on demand and communicates via stdin/stdout JSON-RPC. All logging goes to stderr to avoid polluting the MCP stream.

---

## ADR-005: Embeddings provided by caller

**Date**: 2026-04-26 | **Status**: Accepted

**Context**: AgentCore Memory uses managed Bedrock models to generate embeddings automatically.

**Alternatives considered**:

| Option | Problem |
|--------|---------|
| Bundle ONNX model (all-MiniLM-L6-v2) via `ort` | ~50MB binary size increase; complex cross-compilation |
| Caller provides embeddings | Server stays simple and dependency-free |
| FTS5 only, add vectors later | Loses semantic search capability in MVP |

**Decision**: Caller provides embeddings. The server stores and indexes vectors but doesn't generate them. A future ADR can revisit bundling a local model.

---

## ADR-006: Memory extraction is agent-driven

**Date**: 2026-04-26 | **Status**: Accepted

AgentCore Memory automatically extracts insights from events using a managed LLM pipeline. Locally, there is no managed LLM.

**Decision**: The agent calls `memory.create_memory_record` with the insight text. The server is a storage layer, not an intelligence layer. This keeps the server dependency-free and lets the agent use whatever model it has access to.

---

## ADR-007: Db trait as API contract boundary

**Date**: 2026-04-26 | **Status**: Accepted

**Context**: All business logic modules need database access. The naive approach (expose `&Connection` directly) means every module writes raw SQL and parallel development agents conflict.

**Alternatives considered**:

| Option | Problem |
|--------|---------|
| Raw `&Connection` | No contract; parallel agents conflict on SQL patterns; schema changes scatter across all modules |
| Repository pattern per module | Clean separation but duplicates connection management; cross-cutting queries become awkward |
| Single `Db` trait | One contract; all SQL in one place; parallel agents code against method signatures independently |

**Decision**: Single `Db` trait in `db.rs`. `StoreManager::db()` returns `&dyn Db`. All SQL lives in `impl Db for Connection`. The trait grows as each component adds its method signatures during its design phase.

**Consequence**: Slightly more upfront design work per component (must define trait method signatures before coding). Benefit: parallel agents can work independently; schema changes are single-file.

---

## ADR-008: Make tool methods and param structs pub for integration testing

**Date**: 2026-04-27 | **Status**: Accepted

**Context**: The `#[tool]` macro generates private methods by default. Integration tests (external crates) cannot call private methods.

**Decision**: All 29 tool methods are `pub async fn` and all param structs/enums are `pub`. This is supported by rmcp (their own tests use `pub async fn` on `#[tool]` methods). Integration tests can now exercise the full serde → run() → business logic → serialization path.

**Consequence**: Larger public API surface. Acceptable — the crate is a binary, not a library consumed by other crates.

---

## Pivot: kiro-graph → local-memory-mcp

**Date**: 2026-04-26

**What changed**: Entire project scope and storage engine.

**Why**: The original kiro-graph project was a knowledge graph tool using SurrealDB. After evaluating the SurrealDB BSL 1.1 license, researching alternatives, and clarifying the actual need (agent memory, not a general graph database), the project was reoriented to a focused agent memory server using SQLite.

**What carried forward**: Development workflow, review personas, tracking files, lessons learned, Rust + rmcp + stdio decisions.

**What was rewritten**: All designs, all code, storage engine, data model, tool names and semantics.
