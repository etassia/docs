# Etassia MCP server and agent workflow

`etassia-mcp` is a stdio JSON-RPC 2.0 MCP server shipped with the Ruby gem.
It exposes deterministic diagram verification tools without evaluating
diagram source as code:

| Tool | Input | Result |
|---|---|---|
| `render` | `source` | SVG text rendered through the pinned engine |
| `detect` | `source` | diagram type/notation identifier |
| `version` | — | version triple JSON |
| `hash` | `text` | SHA-256 hex digest |
| `diff` | `source`, `expected` | equality flag and rendered SVG SHA-256 |

Run locally after installing the gem:

```sh
gem install etassia
etassia-mcp
```

Messages are newline-delimited JSON-RPC on stdin/stdout. Supported methods
are `initialize`, `tools/list`, `tools/call`, and the
`notifications/initialized` / `notifications/cancelled` notifications. An
unknown method returns JSON-RPC error `-32601`; a tool failure returns
`-32000` with the exception class and message.

## Agent skill

A reusable skill file lives at `skills/etassia/SKILL.md`. It instructs an
agent to author Mermaid, PlantUML or DOT source, render it through the
deterministic engine, verify the version triple and byte hash, and only then
write the SVG into a document tree. The MCP server is intentionally local
and read-only: no callbacks, shell commands or network access are executed
from diagram source.
