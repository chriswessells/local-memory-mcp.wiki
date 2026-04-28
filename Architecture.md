# Architecture

## System diagram

```
┌─────────────┐     stdio (JSON-RPC)     ┌──────────────────────────┐
│   Kiro /    │ ◄──────────────────────► │  local-memory-mcp binary │
│  Claude     │                          │  (Rust, single binary)   │
└─────────────┘                          │                          │
                                         │  ┌────────────────────┐  │
                                         │  │  rmcp (MCP SDK)    │  │
                                         │  └────────┬───────────┘  │
                                         │           │              │
                                         │  ┌────────▼───────────┐  │
                                         │  │  MemoryServer      │  │
                                         │  │  (tools.rs)        │  │
                                         │  └────────┬───────────┘  │
                                         │           │              │
                                         │  ┌────────▼───────────┐  │
                                         │  │  Business logic    │  │
                                         │  │  events / memories │  │
                                         │  │  graph / search    │  │
                                         │  │  sessions / ns     │  │
                                         │  └────────┬───────────┘  │
                                         │           │              │
                                         │  ┌────────▼───────────┐  │
                                         │  │  Db trait (db.rs)  │  │
                                         │  │  SQLite + FTS5     │  │
                                         │  │  + sqlite-vec      │  │
                                         │  └────────┬───────────┘  │
                                         └───────────┼──────────────┘
                                                     │
                                                     ▼
                                         ~/.local-memory-mcp/
                                             <name>.db (SQLite file)
```

---

## Key decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Rust | Single compiled binary, no runtime deps, safe, fast |
| Database | SQLite (bundled via rusqlite) | Embedded, single-file, public domain, ACID |
| Full-text search | FTS5 (built into SQLite) | BM25 ranking, prefix queries, no extra deps |
| Vector search | sqlite-vec | Embeddable HNSW index, no external service |
| Graph | SQLite edges table + recursive CTEs | Multi-hop traversal without graph DB overhead |
| MCP SDK | `rmcp` crate | Official Rust MCP SDK, macro-driven tool definitions |
| Transport | stdio | Kiro's native MCP transport, launched on demand |
| Storage | One SQLite file per store | Simple backup, ACID across all data types |

---

## Source files

| File | Role |
|------|------|
| `main.rs` | Tokio runtime, tracing init, MCP server startup and shutdown |
| `lib.rs` | Crate root, re-exports |
| `db.rs` | `Db` trait definition + `impl Db for Connection` — all SQL lives here |
| `store.rs` | `StoreManager` — multi-store lifecycle (open, switch, close, delete) |
| `error.rs` | `MemoryError` enum — typed errors for all operations |
| `events.rs` | Short-term memory: event types, validation, business logic |
| `memories.rs` | Long-term memory: memory types, validation, consolidation |
| `graph.rs` | Knowledge graph: edge types, validation, traversal |
| `search.rs` | FTS5 + vector search, RRF hybrid ranking, sanitize_fts_query |
| `sessions.rs` | Checkpoints and branches |
| `namespaces.rs` | Namespace CRUD |
| `tools.rs` | `MemoryServer` struct — all 29 MCP tool handlers |

---

## Layered architecture

```
tools.rs          ← MCP tool handlers (serde, param validation, error mapping)
    │
    ├── events.rs, memories.rs, graph.rs,
    │   search.rs, sessions.rs, namespaces.rs   ← business logic
    │
    └── store.rs (StoreManager)
            │
            └── db.rs (Db trait + impl)    ← all SQL, schema, migrations
                    │
                    └── SQLite + FTS5 + sqlite-vec
```

The `Db` trait is the API contract boundary. Business logic modules call trait methods — they never write raw SQL or touch `rusqlite::Connection` directly. All SQL lives in `impl Db for Connection` in `db.rs`.

---

## Concurrency model

The server is single-tenant. All tool calls serialize through a `std::sync::Mutex<StoreManager>`:

```rust
// Each tool handler:
tokio::task::spawn_blocking({
    let store = self.store.clone();   // Arc<Mutex<StoreManager>>
    move || {
        let mut mgr = store.lock()...;
        let db = mgr.db()?;           // &dyn Db
        business_logic(db, params)
    }
}).await
```

SQLite operations are sub-millisecond at typical scale, making the mutex acceptable for a single-user MCP server.

---

## Search architecture

`memory.recall` supports three modes:

1. **FTS5 only** — `query` provided, no `embedding`. Full-text BM25 search.
2. **Vector only** — `embedding` provided, no `query`. HNSW nearest-neighbor via sqlite-vec.
3. **Hybrid** — both provided. FTS5 and vector results are independently ranked then fused with **Reciprocal Rank Fusion (RRF)** into a single result list. Falls back to vector-only if FTS5 returns no results.

Embeddings are 384-dimensional float32 vectors (matches `all-MiniLM-L6-v2`). The caller generates and provides them — the server only stores and queries.

---

## Shutdown / WAL

`StoreManager` implements `Drop`. On shutdown (client disconnect → `main` returns → drop order), `close_active_best_effort()` checkpoints the SQLite WAL and closes the connection cleanly. A SIGTERM/SIGINT handler triggers the same path via `tokio::select!`.

---

## Components

| # | Component | Files |
|---|-----------|-------|
| 1 | Core DB layer | `db.rs`, `store.rs` |
| 2 | Event tools | `events.rs` |
| 3 | Memory tools | `memories.rs` |
| 4 | Search | `search.rs` |
| 5 | Knowledge graph | `graph.rs` |
| 6 | Session tools | `sessions.rs` |
| 7 | Store management | `store.rs` + `tools.rs` |
| 8 | Namespace tools | `namespaces.rs` |
| 9 | MCP server | `main.rs`, `tools.rs` |
| 10 | CI/CD | `.github/workflows/ci.yml`, `release.yml` |
| 11 | Installers | `install.sh` |
| 12 | Integration & E2E tests | `tests/` |

---

## Performance characteristics

| Operation | Typical latency |
|-----------|----------------|
| Startup | < 10ms |
| Store switch | < 20ms |
| Event write | ~1μs |
| FTS5 search | < 1ms (thousands of memories) |
| Vector search | < 1ms (< 100K vectors, HNSW) |
| Graph traversal | < 1ms (2-3 hops, thousands of edges) |
| Binary size | ~5–10MB (SQLite + sqlite-vec bundled) |
