# Graphviz DOT input notation

Etassia accepts a pure-Ruby DOT subset and renders it through the deterministic
flowchart engine (no Graphviz binary involved). Supported today:

- `digraph` / `graph`, optional `strict`, quoted or bare graph names.
- `rankdir=LR|RL|TB|BT` and `graph [rankdir=...]`; `node [shape=...]` and
  `edge [color=...]` defaults.
- Statements separated by `;` or newline; `//` and `/* ... */` comments.
- Node attributes: `label` (quoted, bare or HTML-like with entities/tags),
  `shape` (`box`, `diamond`, `circle`, `ellipse`, `oval`, `rounded`,
  `stadium`, `roundrectangle` and fallback rectangle).
- HTML-like labels: inline tags such as `<B>` are stripped to their text,
  `<BR>` breaks a line, HTML tables keep one line per row (nested tables
  contribute their rows), and named and numeric entities (`&#91;`, `&lt;`,
  ...) are decoded once. Lines become Mermaid `<br/>` line breaks.
- Directed `->` and undirected `--` edges with optional `label`; `taillabel`,
  `label` and `headlabel` are combined in route order with `<br/>` separators.
- Quoted node ids with escapes and `:port` suffixes (`:port` is accepted and
  dropped; the node identity is the id before the port).
- `{ rank=same; ... }` grouping blocks (members flatten onto the flowchart
  model, since rank groups are not drawn as boxes in Graphviz).
- Subgraphs: named `cluster*` subgraphs and subgraphs with a `label` render as
  flowchart subgraphs (boxes with their title), nested clusters included;
  unlabeled non-cluster subgraphs are grouping blocks and flatten into their
  parent.
- Simple assignments (`x = y`) other than `rankdir`, `rank=same` and block
  `label` are ignored.

Not supported: Graphviz layout algorithms (`dot`, `neato`, `fdp`, `sfdp`,
`twopi`, `circo`), spline routing (`splines=ortho` and friends), record
shapes, arbitrary Graphviz-specific attributes beyond those listed, and exact
Graphviz geometry. Etassia uses its own deterministic flowchart/elkr layout,
so output is structurally and textually compatible rather than byte-identical
to Graphviz. Unsupported constructs raise `Etassia::Parser::ParseError` with
the DOT reason.

## Fidelity corpus

The pinned Graphviz 16.1.3 reference corpus lives in the Ruby repository at
`spec/fixtures_dot/graphviz-16.1.3/`:

- `cases/` — DOT inputs, including the six `lutaml-lml` `generated_dot`
  fixtures under `cases/lml/`;
- `golden/` — the SVGs the Graphviz 16.1.3 `dot -Tsvg` binary renders for
  those inputs;
- `MANIFEST.json` — the Graphviz version, source/golden SHA-256 digests and
  fixture origins.

`rake dot:check` verifies the manifest and hashes; `rake dot:golden`
regenerates the goldens with `GRAPHVIZ_DOT` or
`../tools/graphviz-16.1.3/bin/dot`. The fidelity spec renders each input
through Etassia and requires every text token in the Graphviz golden SVG to
appear in Etassia's SVG.
