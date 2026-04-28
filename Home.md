# local-memory-mcp

A local agent memory MCP server. Single compiled Rust binary, SQLite embedded, no cloud dependencies, no Docker, no runtime. Plug it into Kiro or Claude Code and your agent remembers across sessions.

Inspired by Amazon Bedrock AgentCore Memory — same conceptual model, runs entirely on your machine.

---

## What it does

- **Short-term memory** — stores conversation events (messages, blobs) scoped by actor and session
- **Long-term memory** — stores extracted insights with full-text and vector similarity search
- **Knowledge graph** — typed, traversable relationships between memories
- **Namespaces** — hierarchical organization (`/project/facts`, `/user/preferences`)
- **Sessions** — checkpoints and branches for conversation state management
- **Multi-store** — isolated SQLite files per project or context

---

## Quick links

### User docs
- [Installation](Installation) — install script, manual build, supported platforms
- [Configuration](Configuration) — MCP config, environment variables
- [Tools Reference](Tools-Reference) — all 29 tools with parameters and examples
- [System Prompt Guide](System-Prompt-Guide) — how to write agent prompts for the memory system
- [Best Practices](Best-Practices) — strategies, namespaces, consolidation, graph patterns
- [Multi-Store](Multi-Store) — isolated memory contexts per project

### Developer docs
- [Architecture](Architecture) — system design, components, key decisions
- [Data Model](Data-Model) — full SQLite schema
- [Contributing](Contributing) — design → review → code → review workflow
- [Architecture Decision Records](Architecture-Decision-Records) — pivots and settled choices

---

## Supported platforms

| Platform | Binary |
|----------|--------|
| macOS arm64 | `aarch64-apple-darwin` |
| macOS x86_64 | `x86_64-apple-darwin` |
| Linux x86_64 | `x86_64-unknown-linux-gnu` |
| Linux aarch64 | `aarch64-unknown-linux-gnu` |
