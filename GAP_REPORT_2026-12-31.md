# Etassia gap report — 2027-01-01

## Positioning

Mermaid 13.0.0 (2026-12-16) made DOM-free deterministic Node rendering
table stakes. Etassia's differentiated position is the deterministic
diagram compiler for publishing pipelines: cross-runtime byte identity
(Ruby, Rust, Python, TypeScript), a version triple, Mermaid + PlantUML +
DOT + DIM in one engine, SVG Tiny 1.2 / Metanorma conformance, and
accessible static SVG with no browser, JVM or JS evaluation in the render
path.

## Completed (through 2027-01-01)

- Released and registry-verified: etassia 0.1.4 (RubyGems), etassia-native
  0.1.3 (RubyGems), etassia 0.2.2 (crates.io), etassia 0.1.2 (PyPI with
  audit), etassia 0.1.4 (npm).
- Closed verified issues: #430, #515, #517, #519, #544, #545, #547, #550–#552,
  #554, #556–#558, #561, #562; docs#4/#18/#20–#23/#25/#27–#29/#31/#32,
  py#12–#14/#22–#24, ts#9–#11/#19–#22, site#25–#28/#30/#31/#33/#34,
  etassia-rs #90–#94/#108/#110–#112/#114–#116/#118/#119.
- **DIM 0.2 / EXPRESS-G**: docs#26 closed by etassia/docs#31 (spec,
  dim-0.2 schema, examples), etassia-rs#113 by etassia-rs#117 (parser,
  validation, SVG Tiny renderer, C ABI/wasm, schema/docs sync), elkr#18 by
  etassia/elkr#19 (self-loops, label placement, parallel edges, shape
  anchors), etassia#595 by Ruby Dim 0.2 model PR #597 (0.1 accepted unchanged,
  0.2 default, 0.1 field drift closed).
- **DOT fidelity (#555)**: Graphviz 16.1.3 corpus with MANIFEST hashes and the
  six lutaml-lml generated_dot fixtures; `rake dot:golden` / `dot:check`;
  translator support for nested/labeled clusters, HTML table/entity labels
  and tail/center/head edge labels; Rust DOT/flowchart parity goldens
  (etassia-rs#119); docs#32. All 15 DOT goldens match Ruby byte-for-byte.
- **Native runtime sync**: etassia-rs#118 synced the Mermaid PARG artifact,
  C4 positional element args and ER inline `style` rendering, refreshed the
  drifted c4/state goldens; native-runtime equality is green on the pinned
  Rust commit.
- **Main CI restored**: C4 builder positional/direct params and coverage
  specs, PlantUML set-directive narrowing, corpus verdict evidence refresh,
  docs comparison generated region, ER/flowchart layout-parity recognizers,
  and branch coverage floor.

## Still open

- Mermaid 13 oracle re-pin and corpus rebake (#543).
- Real-font metrics via fontist/fontisan with kerning/bold/italic and shared
  Ruby/Rust tables (#518, etassia-rs #89).
- Package releases for the post-0.1.4 changes (Ruby gem/native, Rust crates,
  Python, TypeScript) remain pending an owner-specified version decision;
  release-plz PRs etassia-rs#109 and elkr#20 remain open.

## Validation snapshot

- Ruby CI: fast-lane and full-lane green on the main CI fix branch (`#598`,
  merge `65e10acd`), including 19-job unit matrix, coverage floor, lint/debt,
  conformance, docs build, links, pins, toolchains, and native-runtime.
- Rust CI: `cargo test --workspace` green on main `effe087` (golden parity for
  all 1,927 cases plus fresh Ruby-generated goldens; 15 DOT goldens
  byte-identical; parse parity skips only the DOT translator type).
- Docs CI: validate green on main `0684227` (DIM 0.2 spec/schema and DOT docs).
- Determinism/version triple and opt-in SVG metadata are implemented across
  Ruby, Rust core/FFI/wasm, Python and TypeScript with local parity tests.

## Remaining work (ordered by impact)

1. **Mermaid 13 oracle** — replace the Mermaid 11 mmdc oracle with Mermaid
   13.0.0's deterministic Node renderer and rebake corpus verdicts,
   layout-parity references and scoreboards (#543).
2. **Real font metrics** — regenerate pinned-face metrics with
   fontist/fontisan (hmtx, GPOS kerning, bold/italic, fallback tables),
   share them with Rust and refresh byte ratchets (#518, etassia-rs #89).
3. **Release train** — pick exact versions and run the repository release
   workflows for the four runtimes and elkr.
