# Data Model

All data lives in a single SQLite file (`~/.local-memory-mcp/<name>.db`). Schema version is tracked via `PRAGMA user_version` — no separate migration table.

---

## Events (short-term memory)

Immutable records of conversation turns and blob data.

```sql
CREATE TABLE IF NOT EXISTS events (
    id          TEXT PRIMARY KEY,              -- UUID v4
    actor_id    TEXT NOT NULL,
    session_id  TEXT NOT NULL,
    event_type  TEXT NOT NULL,                 -- 'conversation' | 'blob'
    role        TEXT,                          -- 'user' | 'assistant' | 'tool' | 'system'
    content     TEXT,                          -- message text (conversation events)
    blob_data   BLOB,                          -- binary content (blob events)
    metadata    TEXT,                          -- JSON object
    branch_id   TEXT,                          -- NULL = main timeline
    created_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    expires_at  TEXT                           -- NULL = no expiry
);

CREATE INDEX IF NOT EXISTS idx_events_session ON events(actor_id, session_id, created_at);
CREATE INDEX IF NOT EXISTS idx_events_branch  ON events(session_id, branch_id, created_at);
CREATE INDEX IF NOT EXISTS idx_events_actor   ON events(actor_id, created_at);
CREATE INDEX IF NOT EXISTS idx_events_expires ON events(expires_at) WHERE expires_at IS NOT NULL;
```

**Immutability**: Events are never updated — only inserted and (on expiry) deleted.

**Blob transport**: `blob_data` is stored as raw bytes in SQLite but transmitted over MCP as a base64-encoded string. The tool layer handles encode/decode at the boundary.

---

## Memories (long-term memory)

Persistent extracted insights with full-text and vector search support.

```sql
CREATE TABLE IF NOT EXISTS memories (
    memory_rowid      INTEGER PRIMARY KEY,     -- stable rowid for FTS5 content-sync
    id                TEXT UNIQUE NOT NULL,    -- UUID v4 (logical key for API/FK references)
    actor_id          TEXT NOT NULL,
    namespace         TEXT DEFAULT 'default',
    strategy          TEXT NOT NULL,           -- 'semantic' | 'summary' | 'user_preference' | 'custom'
    content           TEXT NOT NULL,
    metadata          TEXT,                    -- JSON object
    source_session_id TEXT,
    is_valid          INTEGER DEFAULT 1,       -- 0 = superseded
    superseded_by     TEXT,                    -- ID of replacement memory
    created_at        TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at        TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX IF NOT EXISTS idx_memories_actor    ON memories(actor_id, namespace, is_valid);
CREATE INDEX IF NOT EXISTS idx_memories_strategy ON memories(strategy, is_valid);
CREATE INDEX IF NOT EXISTS idx_memories_session  ON memories(source_session_id);
```

**Audit trail**: `memory.consolidate` with `action="update"` marks the old row `is_valid=0` and sets `superseded_by` to the new memory's ID. Rows are never physically deleted by consolidation — use `memory.delete` for hard deletes.

---

## Memory FTS index

Content-synced FTS5 virtual table for full-text search over memory content.

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS memory_fts USING fts5(
    content,
    content=memories,
    content_rowid=memory_rowid
);
```

**Key**: `memory_fts.rowid = memories.memory_rowid` (INTEGER). FTS5 uses BM25 ranking. Queries are sanitized before execution (special characters stripped to prevent injection).

---

## Memory embeddings (vector search)

sqlite-vec virtual table for HNSW vector similarity search.

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS memory_vec USING vec0(
    memory_id TEXT PRIMARY KEY,    -- memories.id (UUID TEXT)
    embedding float[384]           -- 384-dimensional float32 vector
);
```

**Key**: `memory_vec.memory_id = memories.id` (TEXT UUID). Dimension is fixed at 384 to match `all-MiniLM-L6-v2`. Search returns raw L2 distance; the tool layer converts to similarity scores.

---

## Knowledge edges (graph)

Typed, directed relationships between memories.

```sql
CREATE TABLE IF NOT EXISTS knowledge_edges (
    id             TEXT PRIMARY KEY,                                  -- UUID v4
    from_memory_id TEXT NOT NULL REFERENCES memories(id) ON DELETE CASCADE,
    to_memory_id   TEXT NOT NULL REFERENCES memories(id) ON DELETE CASCADE,
    label          TEXT NOT NULL,                                     -- 'uses', 'depends_on', etc.
    properties     TEXT,                                              -- JSON object
    created_at     TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX IF NOT EXISTS idx_edges_from  ON knowledge_edges(from_memory_id, label);
CREATE INDEX IF NOT EXISTS idx_edges_to    ON knowledge_edges(to_memory_id, label);
CREATE INDEX IF NOT EXISTS idx_edges_label ON knowledge_edges(label);
```

**CASCADE delete**: Deleting a memory removes all its edges automatically.

**Graph traversal**: Multi-hop BFS uses a recursive CTE on this table, capped at 1000 visited nodes.

---

## Namespaces

Hierarchical path registry. Memories reference a namespace by name string — there is no FK constraint (namespaces are advisory structure).

```sql
CREATE TABLE IF NOT EXISTS namespaces (
    name        TEXT PRIMARY KEY,    -- e.g. '/project/preferences'
    description TEXT,
    created_at  TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
```

---

## Checkpoints

Named snapshots of conversation state pointing to a specific event.

```sql
CREATE TABLE IF NOT EXISTS checkpoints (
    id         TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    actor_id   TEXT NOT NULL,
    name       TEXT NOT NULL,
    event_id   TEXT NOT NULL,        -- events.id (no FK — event may expire)
    metadata   TEXT,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE UNIQUE INDEX IF NOT EXISTS idx_checkpoint_name ON checkpoints(session_id, name);
```

---

## Branches

Alternative conversation timelines forked from any event.

```sql
CREATE TABLE IF NOT EXISTS branches (
    id               TEXT PRIMARY KEY,
    session_id       TEXT NOT NULL,
    name             TEXT,                       -- optional human-readable name
    parent_branch_id TEXT,                       -- NULL = forked from main timeline
    root_event_id    TEXT NOT NULL,              -- events.id (fork point)
    created_at       TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE INDEX IF NOT EXISTS idx_branches_session ON branches(session_id);
```

---

## Schema version

```sql
PRAGMA user_version;    -- returns current schema version integer
```

Migrations increment `user_version` atomically. No separate migration table is needed — SQLite's built-in header integer is the single source of truth.

---

## SQLite settings

Applied on every connection open:

```sql
PRAGMA journal_mode = WAL;         -- concurrent readers, single writer, safe crash recovery
PRAGMA foreign_keys = ON;          -- enforce ON DELETE CASCADE on edges
PRAGMA busy_timeout = 5000;        -- 5s timeout if another connection holds the lock
```

WAL checkpoint and connection close happen on graceful shutdown (Drop or signal handler).
