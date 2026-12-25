# Data model

Schema version 1 lives in each store. The SQL below comes from the [migration](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/src/db.rs#L134-L254). Column names such as `from_memory_id` are internal. Use the [tool reference](https://github.com/chriswessells/local-memory-mcp/wiki/Tools-Reference) for MCP argument names.

| Table | Purpose |
|---|---|
| `events` | Immutable turns or blobs, grouped by actor and session. Cleanup explicitly removes expired events. |
| `memories` | Durable insights. Updating creates a replacement and marks the old record invalid. |
| `knowledge_edges` | Directed relationships. Hard deletion of an endpoint cascades to its edges. |
| `memory_fts` and `memory_vec` | Text index maintained by triggers and optional caller-supplied embeddings. |
| `namespaces` | Store-wide path registry. Records can exist without a registered path. |
| `checkpoints` and `branches` | Named event references and conversation forks. |

## Schema

```sql
CREATE TABLE IF NOT EXISTS events (
    id TEXT PRIMARY KEY,
    actor_id TEXT NOT NULL,
    session_id TEXT NOT NULL,
    event_type TEXT NOT NULL,
    role TEXT,
    content TEXT,
    blob_data BLOB,
    metadata TEXT,
    branch_id TEXT,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    expires_at TEXT
);
CREATE INDEX IF NOT EXISTS idx_events_session ON events(actor_id, session_id, created_at);
CREATE INDEX IF NOT EXISTS idx_events_branch ON events(session_id, branch_id, created_at);
CREATE INDEX IF NOT EXISTS idx_events_actor ON events(actor_id, created_at);
CREATE INDEX IF NOT EXISTS idx_events_expires ON events(expires_at) WHERE expires_at IS NOT NULL;

CREATE TABLE IF NOT EXISTS memories (
    memory_rowid INTEGER PRIMARY KEY,
    id TEXT UNIQUE NOT NULL,
    actor_id TEXT NOT NULL,
    namespace TEXT DEFAULT 'default',
    strategy TEXT NOT NULL,
    content TEXT NOT NULL,
    metadata TEXT,
    source_session_id TEXT,
    is_valid INTEGER DEFAULT 1,
    superseded_by TEXT,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now')),
    updated_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
CREATE INDEX IF NOT EXISTS idx_memories_actor ON memories(actor_id, namespace, is_valid);
CREATE INDEX IF NOT EXISTS idx_memories_strategy ON memories(strategy, is_valid);

CREATE TABLE IF NOT EXISTS knowledge_edges (
    id TEXT PRIMARY KEY,
    from_memory_id TEXT NOT NULL REFERENCES memories(id) ON DELETE CASCADE,
    to_memory_id TEXT NOT NULL REFERENCES memories(id) ON DELETE CASCADE,
    label TEXT NOT NULL,
    properties TEXT,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
CREATE INDEX IF NOT EXISTS idx_edges_from ON knowledge_edges(from_memory_id, label);
CREATE INDEX IF NOT EXISTS idx_edges_to ON knowledge_edges(to_memory_id, label);
CREATE INDEX IF NOT EXISTS idx_edges_label ON knowledge_edges(label);

CREATE VIRTUAL TABLE IF NOT EXISTS memory_vec USING vec0(
    memory_id TEXT PRIMARY KEY,
    embedding float[384]
);

CREATE VIRTUAL TABLE IF NOT EXISTS memory_fts USING fts5(
    content,
    content=memories,
    content_rowid=memory_rowid
);

CREATE TRIGGER IF NOT EXISTS memory_fts_insert AFTER INSERT ON memories BEGIN
    INSERT INTO memory_fts(rowid, content) VALUES (new.memory_rowid, new.content);
END;
CREATE TRIGGER IF NOT EXISTS memory_fts_delete AFTER DELETE ON memories BEGIN
    INSERT INTO memory_fts(memory_fts, rowid, content)
        VALUES ('delete', old.memory_rowid, old.content);
END;
CREATE TRIGGER IF NOT EXISTS memory_fts_update AFTER UPDATE OF content ON memories BEGIN
    INSERT INTO memory_fts(memory_fts, rowid, content)
        VALUES ('delete', old.memory_rowid, old.content);
    INSERT INTO memory_fts(rowid, content) VALUES (new.memory_rowid, new.content);
END;

CREATE TABLE IF NOT EXISTS namespaces (
    name TEXT PRIMARY KEY,
    description TEXT,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);

CREATE TABLE IF NOT EXISTS checkpoints (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    actor_id TEXT NOT NULL,
    name TEXT NOT NULL,
    event_id TEXT NOT NULL,
    metadata TEXT,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
CREATE UNIQUE INDEX IF NOT EXISTS idx_checkpoint_name ON checkpoints(session_id, name);

CREATE TABLE IF NOT EXISTS branches (
    id TEXT PRIMARY KEY,
    session_id TEXT NOT NULL,
    name TEXT,
    parent_branch_id TEXT,
    root_event_id TEXT NOT NULL,
    created_at TEXT NOT NULL DEFAULT (strftime('%Y-%m-%dT%H:%M:%SZ', 'now'))
);
CREATE INDEX IF NOT EXISTS idx_branches_session ON branches(session_id);
```

## Connection settings

Each connection uses WAL, foreign keys, exclusive locking and a five-second busy timeout. Synchronous mode defaults to FULL. See [Configuration](https://github.com/chriswessells/local-memory-mcp/wiki/Configuration) and [backup instructions](https://github.com/chriswessells/local-memory-mcp/wiki/Multi-Store).
