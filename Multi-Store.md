# Multi-Store

`local-memory-mcp` supports multiple isolated memory stores. Each store is a separate SQLite file. One store is active at a time.

---

## How it works

```
~/.local-memory-mcp/
├── default.db    ← opened on startup
├── work.db       ← switch with memory.switch_store
├── research.db
└── ...
```

On startup, `default.db` is opened (created if new). All tool calls operate against the active store. Switching stores closes the current connection and opens the new one — there is no cross-store query.

---

## Tools

### Switch the active store

```
memory.switch_store(name="work")
→ {"store": "work"}
```

Creates the store if it doesn't exist. The new store gets a fresh schema on first use.

### Check which store is active

```
memory.current_store()
→ {"store": "work"}
```

### List all stores

```
memory.list_stores()
→ [{name: "default", path: "~/.local-memory-mcp/default.db", size_bytes: 204800},
   {name: "work", path: "~/.local-memory-mcp/work.db", size_bytes: 8192}]
```

### Delete a store

```
memory.delete_store(name="old-project")
→ {"deleted": true}
```

You cannot delete the currently active store. Switch to a different store first.

---

## When to use multiple stores

**Good reasons to switch stores:**
- Different people or AI agents with strict data isolation requirements
- Compliance boundary — data that must not mix
- Clean-slate testing environment
- Archiving a completed project while starting fresh

**Use namespaces instead when:**
- Organizing memories within a single project (`/project/decisions`, `/project/facts`)
- Separating memory types for the same actor (`semantic` vs `summary` strategy)
- Anything where you might want cross-project recall

---

## Backup and restore

A store is a single file. Backup is a file copy:

```bash
cp ~/.local-memory-mcp/work.db ~/backups/work-$(date +%Y%m%d).db
```

Restore by copying back. Make sure `local-memory-mcp` is not running (or has switched to a different store) before overwriting.

---

## Store naming rules

Store names must be 1–64 characters: alphanumeric, hyphens (`-`), and underscores (`_`). No path separators, no dots. Examples:

```
default         ✓
work            ✓
my-project      ✓
project_2026    ✓
../escape       ✗
.hidden         ✗
```

---

## Environment variable override

Set `LOCAL_MEMORY_HOME` to store all `.db` files in a different directory:

```bash
LOCAL_MEMORY_HOME=/Volumes/external/memories local-memory-mcp
```

All stores (including `default.db`) will be read from and written to that directory.
