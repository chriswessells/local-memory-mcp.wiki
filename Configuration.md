# Configuration

## MCP config

Add to your MCP config file (location depends on your client):

```json
{
  "mcpServers": {
    "local-memory": {
      "command": "/path/to/local-memory-mcp",
      "args": []
    }
  }
}
```

Replace `/path/to/local-memory-mcp` with the output of `which local-memory-mcp` if installed via the install script (`~/.local/bin/local-memory-mcp`).

### Kiro

```bash
kiro-cli mcp add \
  --name local-memory \
  --scope global \
  --command ~/.local/bin/local-memory-mcp
```

### Claude Code

Edit `~/.claude/settings.json` (global) or `.claude/settings.json` (project):

```json
{
  "mcpServers": {
    "local-memory": {
      "command": "/Users/you/.local/bin/local-memory-mcp",
      "args": []
    }
  }
}
```

---

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `LOCAL_MEMORY_HOME` | `~/.local-memory-mcp` | Directory for all memory store files |
| `LOCAL_MEMORY_SYNC` | `full` | SQLite sync mode. `full` = safe, `normal` = faster but less durable on power loss |
| `RUST_LOG` | `info` | Log level for stderr tracing. Values: `error`, `warn`, `info`, `debug`, `trace` |

### Examples

```bash
# Use a custom data directory
LOCAL_MEMORY_HOME=/data/memories local-memory-mcp

# Reduce durability for speed (development use)
LOCAL_MEMORY_SYNC=normal local-memory-mcp

# Enable debug logging
RUST_LOG=debug local-memory-mcp
```

In MCP config:

```json
{
  "mcpServers": {
    "local-memory": {
      "command": "/path/to/local-memory-mcp",
      "args": [],
      "env": {
        "LOCAL_MEMORY_HOME": "/data/memories",
        "RUST_LOG": "info"
      }
    }
  }
}
```

---

## Logging

All logs go to **stderr**. MCP uses stdout for JSON-RPC — the two never mix.

Logs are structured (tracing-subscriber format):

```
2026-04-27T14:00:01Z  INFO local_memory_mcp: local-memory-mcp started store=default
2026-04-27T14:00:02Z  INFO local_memory_mcp: request completed tool=memory.recall
```

Set `RUST_LOG=debug` to see per-query timings.

---

## Startup behavior

1. Resolves `LOCAL_MEMORY_HOME` (creates directory if needed)
2. Opens `default.db` (creates with schema if new)
3. Logs startup with active store name
4. Begins serving MCP over stdio

If another instance already holds the SQLite lock on `default.db`, startup prints a human-readable error and exits.
