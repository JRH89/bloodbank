# bloodbank

**Zero-Recipe CLI Tool Installer & Manager for [Blood](https://github.com/anomalyco/blood)** (`cargo install` for Blood) — written in pure, dependency-free Blood (`std` only, `867 KB` native binary, 0 external deps, 0 lint findings).

[![CI](https://github.com/JRH89/bloodbank/actions/workflows/ci.yml/badge.svg)](https://github.com/JRH89/bloodbank/actions/workflows/ci.yml)
[![Release](https://github.com/JRH89/bloodbank/actions/workflows/release.yml/badge.svg)](https://github.com/JRH89/bloodbank/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-dc2626.svg)](LICENSE)

🌐 **Live Site:** https://jrh89.github.io/bloodbank/

## Demo

<div align="center">
  <img src="docs/assets/bloodbank-preview.gif" alt="Bloodbank Demo" width="840">
  <br>
  <sub>Full 1080p launch video with audio: <a href="docs/assets/bloodbank-demo.mp4"><code>docs/assets/bloodbank-demo.mp4</code></a> · Interactive site: <a href="https://jrh89.github.io/bloodbank/">jrh89.github.io/bloodbank</a></sub>
</div>

## Features

- **Prebuilt + SHA-256 First:** Checks GitHub Releases for `<tool>-<target>.tar.gz`, verifies against `SHA256SUMS.txt`, and installs executables into `~/.blood/bin` with mode `0755`.
- **Automatic `blood build` Source Fallback:** If no prebuilt binary exists for your host target (or when `--from-source` is passed), shallow-clones `owner/repo[@tag]` and compiles via `blood build`. Also installs local Blood packages via `bloodbank install .`.
- **Live Ecosystem Search (`bloodbank search`):** Searches the live `blood.so` / `awesome-blood` catalog with a curated offline fallback so short names (`lancet`, `vein`, `serum`, `bloodbank`, `thorn`, `bpack`) resolve automatically.
- **Manifest & Lifecycle Management:** Tracks every installed tool, version, install method, path, and SHA-256 digest in `~/.blood/bloodbank.json` for clean `list`, `update`, and `uninstall`.
- **Integrity Auditing (`bloodbank doctor`):** Verifies the `blood` compiler, `~/.blood/bin` on `PATH`, system helpers (`curl`, `git`, `tar`), and re-hashes every installed binary against the manifest.
- **Built-in MCP Server (`bloodbank mcp`):** Exposes `bloodbank_search`, `bloodbank_install`, `bloodbank_list`, and `bloodbank_doctor` over JSON-RPC 2.0 stdio for coding agents.
- **Zero Dependencies:** Pure Blood `v0.0.25+` using only `std` (`std.bytes`, `std.sys.Fs`, `std.sys.Process`, `std.json`).

## Quick Install

### Prebuilt Binary (Linux x86_64 / Linux arm64 / macOS arm64)

```sh
curl -fsSL https://raw.githubusercontent.com/JRH89/bloodbank/main/install.sh | sh
```

### Build from Source

```sh
git clone https://github.com/JRH89/bloodbank.git
cd bloodbank
blood test && blood check && blood lint && blood build -o bloodbank
```

## CLI Reference

| Command | Aliases | Description |
|---|---|---|
| `bloodbank install <SPEC...>` | `add`, `i` | Install Blood CLI tool(s) by short name (`lancet`), `owner/repo[@tag]`, URL, or local directory (`.`). |
| `bloodbank search [QUERY]` | `find`, `s` | Search the live `blood.so` / `awesome-blood` catalog (or offline built-in catalog with `--offline`). |
| `bloodbank list` | `ls` | List installed Blood tools, versions, install methods (`binary` / `source` / `local`), and paths. |
| `bloodbank update [NAME\|--all]` | `upgrade`, `up` | Upgrade one or all installed tools to their latest release (or rebuild local packages). |
| `bloodbank uninstall <NAME>` | `remove`, `rm` | Remove an installed tool binary from `~/.blood/bin` and its receipt from `~/.blood/bloodbank.json`. |
| `bloodbank doctor` | `check` | Verify `blood`, `PATH`, host target, `curl`/`git`/`tar`, and SHA-256 integrity of installed binaries. |
| `bloodbank mcp` | — | Start the JSON-RPC 2.0 stdio MCP server for coding agents. |

### Common Options

- `--from-source` — Skip prebuilt release archives and compile via `blood build`
- `--all` — Update all installed tools (with `update`)
- `--offline` — Use built-in / cached catalog only
- `--bin-dir <DIR>` — Override install directory (default: `~/.blood/bin`)
- `--manifest <FILE>` — Override manifest path (default: `~/.blood/bloodbank.json`)
- `--json` — Emit structured JSON output
- `-q, --quiet` — Suppress progress messages on stderr

### Examples

```sh
# Install the Blood DevTools Suite in one command
bloodbank install lancet vein serum

# Install a pinned release tag or force a source build
bloodbank install JRH89/vein@v1.0.1 --from-source

# Build and install a local Blood CLI package onto PATH
bloodbank install .

# Audit toolchain, PATH, and installed binary SHA-256 checksums
bloodbank doctor --json
```

## MCP Configuration

Add `bloodbank` to your MCP client (Claude Code, Cursor, Antigravity, etc.):

```json
{
  "mcpServers": {
    "bloodbank": {
      "command": "bloodbank",
      "args": ["mcp"]
    }
  }
}
```

### Exposed MCP Tools

| Tool | Description |
|---|---|
| `bloodbank_search` | Search the Blood ecosystem catalog (`blood.so` / `awesome-blood`) for CLI tools and packages. |
| `bloodbank_install` | Install a Blood CLI tool into `~/.blood/bin` (SHA-256 verified prebuilt binary with automatic `blood build` fallback). |
| `bloodbank_list` | List Blood CLI tools currently installed in `~/.blood/bin` by `bloodbank`. |
| `bloodbank_doctor` | Check Blood toolchain, `~/.blood/bin` `PATH`, system helpers, and installed binary SHA-256 integrity. |

## Architecture

| File | Purpose |
|---|---|
| `types.blood` | `ToolSpec`, `CatalogEntry`, `InstalledTool`, `Manifest`, `DoctorCheck`, `DoctorReport`, `BankError`, spec/checksum parsers |
| `store.blood` | `~/.blood/bloodbank.json` manifest persistence, upsert/remove helpers, default path resolution |
| `catalog.blood` | Live `registry.json` + built-in catalog + `awesome-blood` Markdown parser, cache, and substring search |
| `registry.json` | Curated short-name registry (PR your Blood CLI tool here for `bloodbank install <name>`) |
| `installer.blood` | GitHub Releases prebuilt downloader, `SHA256SUMS.txt` verifier, `blood build` source fallback, `run_doctor` |
| `mcp.blood` | JSON-RPC 2.0 stdio MCP server (`bloodbank_search`, `bloodbank_install`, `bloodbank_list`, `bloodbank_doctor`) |
| `main.blood` | CLI (`install`, `search`, `list`, `update`, `uninstall`, `doctor`, `mcp`, `--help`, `--version`) |
| `bloodbank_tests.blood` | Unit + integration test suite |

## Add Your Tool to the Registry

Any Blood CLI repo already works out of the box with `bloodbank install owner/repo` — no registration needed.

To register a **short name** (so users can run `bloodbank install mytool` and find it in `bloodbank search`), open a PR adding an entry to [`registry.json`](registry.json):

```json
{
  "name": "mytool",
  "repo": "youruser/mytool",
  "description": "One-line description of your Blood CLI",
  "category": "Developer Tools",
  "url": "https://github.com/youruser/mytool"
}
```

- **Catalog priority:** `bloodbank` checks `registry.json` first, then falls back to the live [`neiii/awesome-blood`](https://github.com/neiii/awesome-blood) index.
- **Fast prebuilt installs (optional):** Attach `<name>-linux-x86_64.tar.gz` (and/or `linux-arm64`, `macos-arm64`) plus `SHA256SUMS.txt` to your GitHub Releases and `bloodbank` will verify and install the binary directly instead of compiling from source.

## Blood DevTools Suite

Bloodbank is part of a pure-Blood, zero-dependency developer tooling suite:

| Tool | Purpose | Links |
|---|---|---|
| **[bloodbank](https://jrh89.github.io/bloodbank/)** | Zero-recipe CLI tool installer & manager (`cargo install` for Blood) *(this repo)* | [GitHub](https://github.com/JRH89/bloodbank) · [Landing Page](https://jrh89.github.io/bloodbank/) |
| **[lancet](https://jrh89.github.io/lancet/)** | Incremental mutation testing, interactive TUI & MCP server | [GitHub](https://github.com/JRH89/lancet) · [Landing Page](https://jrh89.github.io/lancet/) · [blood.so](https://blood.so/project/jrh89--lancet/) |
| **[vein](https://jrh89.github.io/vein/)** | Semantic Git diff, typed `needs`/`fails` effect-drift auditor & MCP server | [GitHub](https://github.com/JRH89/vein) · [Landing Page](https://jrh89.github.io/vein/) · [blood.so](https://blood.so/project/jrh89--vein/) |
| **[serum](https://jrh89.github.io/serum/)** | Effect-aware static API docs, `llms.txt` exporter & MCP server | [GitHub](https://github.com/JRH89/serum) · [Landing Page](https://jrh89.github.io/serum/) · [blood.so](https://blood.so/project/jrh89--serum/) |
| **[ekg](https://jrh89.github.io/ekg/)** | Pure-Blood SVG & terminal charting library + CLI + MCP server | [GitHub](https://github.com/JRH89/ekg) · [Landing Page](https://jrh89.github.io/ekg/) |
| **[aorta](https://jrh89.github.io/aorta/)** | Pure-Blood HTTP router, middleware & OpenAPI 3.1 framework + CLI | [GitHub](https://github.com/JRH89/aorta) · [Landing Page](https://jrh89.github.io/aorta/) |
| **[coagulate](https://jrh89.github.io/coagulate/)** | Zod-style runtime schema validator & JSON Schema 2020-12 generator | [GitHub](https://github.com/JRH89/coagulate) · [Landing Page](https://jrh89.github.io/coagulate/) |
| **[plasma](https://jrh89.github.io/plasma/)** | Pure-Blood UI component kit & design system (`shadcn/ui` for Blood) | [GitHub](https://github.com/JRH89/plasma) · [Landing Page](https://jrh89.github.io/plasma/) |

## License

MIT — Copyright (c) 2026 Jared Hooker.
