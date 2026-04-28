# Installation

## One-line install (macOS and Linux)

```bash
curl --proto '=https' --tlsv1.2 -fsSL \
  https://raw.githubusercontent.com/chriswessells/local-memory-mcp/main/install.sh | bash
```

The script:
1. Detects your platform
2. Downloads the release binary from GitHub
3. Verifies the SHA256 checksum
4. Installs to `~/.local/bin/local-memory-mcp`
5. Prints the MCP config snippet to add

### Custom install directory

```bash
INSTALL_DIR=/usr/local/bin \
  curl --proto '=https' --tlsv1.2 -fsSL \
  https://raw.githubusercontent.com/chriswessells/local-memory-mcp/main/install.sh | bash
```

### Supported platforms

| Platform | Status |
|----------|--------|
| macOS arm64 (Apple Silicon) | Supported |
| macOS x86_64 (Intel) | Supported |
| Linux x86_64 | Supported |
| Linux aarch64 | Supported |
| Windows | Build from source |

---

## Build from source

Requires Rust stable (1.75+) and `cargo`.

```bash
git clone https://github.com/chriswessells/local-memory-mcp.git
cd local-memory-mcp
cargo build --release
# binary at: target/release/local-memory-mcp
```

Or install directly to your Cargo bin directory:

```bash
cargo install --path .
```

### Dependencies

All dependencies are compiled into the binary — no system libraries needed. SQLite, FTS5, and sqlite-vec are bundled via `rusqlite`'s `bundled` feature.

---

## Verify the installation

```bash
local-memory-mcp --version   # not yet implemented — check with:
which local-memory-mcp
```

---

## Data location

Memory stores are kept at `~/.local-memory-mcp/`. Override with the `LOCAL_MEMORY_HOME` environment variable.

```
~/.local-memory-mcp/
├── default.db    ← opened on startup
├── work.db       ← additional stores
└── ...
```

---

## Uninstall

```bash
rm ~/.local/bin/local-memory-mcp
rm -rf ~/.local-memory-mcp   # removes all memory data
```
