# Installation

## macOS and Linux

The installer supports Apple Silicon and Linux on x86_64 or ARM64. Download the script, inspect it and run it from the same directory.

```bash
curl --proto '=https' --tlsv1.2 -fsSL https://raw.githubusercontent.com/chriswessells/local-memory-mcp/main/install.sh -o install.sh
less install.sh
bash install.sh
```

The [installer](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/install.sh) checks the release checksum and installs into `~/.local/bin` by default. For a custom location, run `INSTALL_DIR=/your/bin bash install.sh` instead. Copy the printed configuration into your MCP client.

## Windows x86_64

Download the `x86_64-pc-windows-msvc` archive and checksums from [Releases](https://github.com/chriswessells/local-memory-mcp/releases). Compare the archive’s SHA-256 with the published value, extract the executable and set the MCP command to its absolute path. Escape backslashes in JSON, for example `"C:\\Tools\\local-memory-mcp.exe"`.

## Build from source

Install Rust, Cargo and a C compiler for bundled SQLite.

```bash
git clone https://github.com/chriswessells/local-memory-mcp.git
cd local-memory-mcp
cargo build --locked --release
```

Use the executable under `target/release`. See [Configuration](https://github.com/chriswessells/local-memory-mcp/wiki/Configuration) and [First session](https://github.com/chriswessells/local-memory-mcp/wiki/First-Session) to verify the installation. The server waits for MCP messages on standard input when launched directly.

## Uninstall

Stop the client, remove the server entry and remove the installed executable. Keep the [store directory](https://github.com/chriswessells/local-memory-mcp/wiki/Multi-Store) if you want to reuse your records.
