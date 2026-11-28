# webmcp-r (Rust WebMCP Server)

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](./LICENSE)
[![Rust 2021](https://img.shields.io/badge/rust-2021-orange.svg)](https://www.rust-lang.org/)

A native Rust implementation of the **WebMCP** Model Context Protocol (MCP) search and page-parsing server, powered by the embedded **Obscura** browser engine (`obscura`) and pure-Rust PDF extraction (`pdf-extract`). No Node.js, Playwright, Camoufox, or CloakBrowser runtime is required.

## Key Features

- **Embedded Browser Pool (`src/browser.rs`)**: Spawns `available_parallelism().clamp(2, 6)` dedicated worker threads, each running an `obscura::Browser` with a `current_thread` Tokio runtime.
- **Multi-Engine Search (`src/search.rs`)**: Supports `yahoojapan`, `google`, `bing`, and `duckduckgo` with locale-aware URL construction, redirect/ad filtering, Yahoo! Japan multi-page pagination (up to 3 pages), and query-term relevance filtering.
- **HTML & PDF Extraction**: Custom DOM walker extracts semantic main containers with inline Markdown `[label](url)` links; detects and extracts PDFs in-memory via `pdf-extract`.
- **Deep Search (`src/tools.rs`)**: Parallel multi-engine search, URL normalization/deduplication (stripping fragments and tracking parameters), cross-engine consensus ranking, and budgeted concurrent page parsing (`WEBMCP_DEEP_SEARCH_TIMEOUT_MS`, default `22000ms`).
- **JSON-RPC 2.0 over stdio (`src/mcp.rs`)**: Implements MCP protocol `2024-11-05` (`initialize`, `ping`, `tools/list`, `tools/call`).

## Build & Test

```bash
# Standard release build
cargo build --release

# Optional: enable Obscura anti-bot stealth feature (pulls wreq/BoringSSL)
cargo build --release --features stealth

# Run unit tests
cargo test
```

The compiled binary is output to `target/release/webmcp`.

## Usage

### CLI Commands

```bash
# Start MCP server over stdio
./target/release/webmcp serve

# Single-engine search (default engine: yahoojapan)
./target/release/webmcp search "民法 消滅時効" yahoojapan --language ja-JP --max-results 10

# Deep search (defaults: all 4 engines, max-results 5, parsers 5)
./target/release/webmcp deep-search "労働基準法 解雇" --engines yahoojapan,google --max-results 3 --parsers 5 --language ja-JP

# List supported engines
./target/release/webmcp engines

# Version / Help
./target/release/webmcp --version
./target/release/webmcp --help
```

### MCP Client Configuration (`mcpServers`)

```json
{
  "mcpServers": {
    "webmcp": {
      "command": "/path/to/webmcp-r/target/release/webmcp",
      "args": ["serve"],
      "env": {
        "SEARCH_LOCALE": "ja-JP",
        "SEARCH_TIMEZONE": "Asia/Tokyo"
      }
    }
  }
}
```

## Available MCP Tools (6)

| Tool | Required Params | Optional Params (Defaults) |
| :--- | :--- | :--- |
| `search` | `query` (or `keyword`) | `engine` (`yahoojapan`), `maxResults` (`20`), `language` (`ja-JP`) |
| `search_multiple` | `query`, `engines` | `maxResults` (`20`), `language` (`ja-JP`) |
| `deep_search` | `query`, `engines`, `language` | `max_results` (`5`), `parser_num` (`5`) |
| `parse_url` | `url` | `maxContentLength` (`50000`), `parseTimeout` (`60000`), `navigationTimeout` (`30000`), `maxRetries` (`1`), `waitUntil` (`load`), `language` (`ja-JP`), `headless` (`true`) |
| `get_available_engines` | — | — |
| `set_language` | `language` | — |

## Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `SEARCH_LOCALE` | `ja-JP` | Default search and browser locale |
| `SEARCH_TIMEZONE` | `Asia/Tokyo` | Timezone passed to `OBSCURA_TIMEZONE` before V8/ICU init |
| `WEBMCP_DEEP_SEARCH_TIMEOUT_MS` | `22000` | Overall wall-clock budget (ms, min `2000`) for `deep_search` |

## Project Structure

```text
webmcp-r/
├── Cargo.toml
├── LICENSE
├── README.md
└── src/
    ├── main.rs      # CLI entrypoint & env initialization
    ├── mcp.rs       # JSON-RPC 2.0 stdio transport & MCP handlers
    ├── browser.rs   # Obscura worker pool, DOM extraction, PDF extraction
    ├── search.rs    # Google, Bing, DuckDuckGo, Yahoo! Japan scrapers
    └── tools.rs     # MCP tool schemas & deep_search orchestration
```
