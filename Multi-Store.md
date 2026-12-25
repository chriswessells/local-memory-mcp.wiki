# Managing stores

Each store is a SQLite database in `LOCAL_MEMORY_HOME` (default `~/.local-memory-mcp`). The server opens `default.db` at startup. All subsequent requests share the active store on that server.

## Choose a scope

| Need | Use |
|---|---|
| Separate project databases | `store.switch` with a stable name |
| Multiple topics in one database | A namespace such as `/atlas/decisions` |
| Separate histories within a store | A consistent `actor_id` for each user or agent |
| Independent running clients | Separate absolute `LOCAL_MEMORY_HOME` directories |

Actor IDs are supplied by the caller. Restrict filesystem and client access accordingly.

## Switch and verify

1. Call `store.list` with `{}` and check the spelling. Switching to a new name creates a database.
2. Call `store.switch` with `{"name":"atlas"}`. Use 1–64 ASCII letters, digits, underscores or hyphens, starting with a letter or digit. Avoid Windows device names.
3. Call `store.current` with `{}` before writing. To return, switch to `default`.

If a switch fails, explicitly reopen the previous store and check its name. The previous connection may already be closed ([#8](https://github.com/chriswessells/local-memory-mcp/issues/8)).

## Back up and restore

Stop all clients using the directory. Copy the whole directory, including any SQLite sidecar files, to a separate location. To test the backup, start a single client with `LOCAL_MEMORY_HOME` pointing at a disposable copy, switch to the expected store and retrieve a known record. Keep the original directory until verification succeeds.

## Deletion precautions for v0.2.1

Avoid `store.delete` while any instance uses the target. A differently capitalized name can refer to the active file ([#5](https://github.com/chriswessells/local-memory-mcp/issues/5)), and another server can hold the target open ([#6](https://github.com/chriswessells/local-memory-mcp/issues/6)). Back up first. Never remove WAL or SHM files manually.

[Storage design](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/design/core-db-layer.md) · [Store implementation](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/src/store.rs)
