# Graphviz DOT input notation

Etassia accepts a pure-Ruby DOT subset and renders it through the deterministic
flowchart engine (no Graphviz binary involved). Supported today:

- `digraph` / `graph`, optional `strict`, quoted or bare graph names.
- `rankdir=LR|RL|TB|BT` and `graph [rankdir=...]`; `node [shape=...]` defaults.
- Statements separated by `;` or newline; `//` and `/* ... */` comments.
- Node attributes: `label` (quoted, bare or HTML-like with entities/tags),
  `shape` (`box`, `diamond`, `circle`, `ellipse`, `oval`, `rounded`,
  `stadium`, `roundrectangle` and fallback rectangle).
- Directed `->` and undirected `--` edges with optional `label`.
- Quoted node ids with escapes and `:port` suffixes.
- `{ rank=same; ... }` blocks and flat `subgraph cluster_*` groups, flattened
  onto the flowchart model.
- Simple assignments (`x = y`) are ignored.

Not supported: nested subgraphs, arbitrary Graphviz layout algorithms,
record shapes or Graphviz-specific attributes beyond those listed. Unsupported
constructs raise `Etassia::Parser::ParseError` with the DOT reason; Graphviz
16.1.3 golden corpus fidelity is tracked by #555.
