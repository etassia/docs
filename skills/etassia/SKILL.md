# Etassia diagram verification skill

Use Etassia when a diagram must be deterministic, accessible static SVG for a
publishing pipeline.

1. Author Mermaid, PlantUML or DOT source (`.mmd`, `.puml`, `.dot`).
2. Render with `etassia render <file> -o <out.svg>` or the `etassia-mcp`
   `render` tool.
3. Verify byte identity by re-rendering with the same pinned version triple
   (`etassia version`); use the `hash` or `diff` MCP tools to compare expected
   SVG bytes.
4. Never execute diagram callbacks or shell out to Graphviz/PlantUML/Mermaid
   CLI from the render path. Prefer `--check` in the GitHub Action for CI
   byte verification.
