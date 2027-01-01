# Etassia gap report — 2027-01-02

## Positioning

Mermaid 13.0.0 (2026-12-16) made DOM-free deterministic Node rendering
table stakes. Etassia's differentiated position is the deterministic
diagram compiler for publishing pipelines: cross-runtime byte identity
(Ruby, Rust, Python, TypeScript), a version triple, Mermaid + PlantUML +
DOT + DIM in one engine, SVG Tiny 1.2 / Metanorma conformance, and
accessible static SVG with no browser, JVM or JS evaluation in the render
path.

## Completed (through 2027-01-02)

- **D2 0.12 and Structurizr DSL**: new notations in the Ruby reference
  (etassia#606), Rust engine (etassia-rs#128), and the Python and TypeScript
  bindings, with 11 new goldens (6 D2, 5 Structurizr; corpus 1,950 cases)
  byte-identical across Ruby, Rust, Python and TypeScript. D2 supports
  shapes, containers, connections and chains, labels, quoted keys, classes,
  styles, directions, sql-table fields, sequence layout and d2-config
  accessibility metadata; Structurizr translates workspace/model/views to
  Mermaid C4 with systemLandscape, systemContext, container, component and
  dynamic views, groups/boundaries, include/exclude and hierarchical
  identifiers. Documented subsets: D2 globs/imports/layers/scenarios/grids
  are not applied; Structurizr styles/themes/`!include`/scripts/plugins are
  not applied and the first renderable view is rendered. Ruby and Rust
  detection claims and parse errors are aligned, and docs#39 records the
  notations and architecture.
- **News audit (site#35)**: both 800+ word etassia.org blog posts now address
  the reader (you/your, we) and the blog layout emits BlogPosting and
  BreadcrumbList JSON-LD with timezone-qualified `datePublished`/`dateModified`,
  author, publisher, image and `mainEntityOfPage`; CI green, merged `d204667`.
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
- **Release train**: etassia 0.1.5, etassia-native 0.1.4, etassia-rs 0.2.3,
  elkr 0.2.1, etassia-py 0.1.3, etassia-ts 0.1.5.
- **Mermaid 13 oracle (#543)**: oracle pinned to Mermaid 13.0.0 via the
  DOM-free Node renderer (mermaid-cli/Puppeteer removed), oracle verdicts and
  all scoreboards re-baked with `"oracle": "mermaid 13.0.0"`, layout parity
  re-recorded (1588 cases, 0 hard failures), coverage matrix and compatibility
  docs refreshed; deltas and declined Mermaid 13 types are recorded in
  `ORACLE_MERMAID_13.md`.
- **Real-font metrics (#518, etassia-rs #89)**: TextMeasurement advance and
  GPOS/kern tables generated from pinned fonts through fontisan for Arial,
  Trebuchet, DejaVu and Times in Regular, Bold, Italic and Bold Italic; kerning
  applied by default for Arial/Trebuchet/Times and opt-in for DejaVu; Rust
  tables, bit-exact text parity and golden corpus updated, with a new
  kerning/CJK/emoji golden; layout parity re-measured and the reviewed
  `config/font-metrics.yml` pin is the font-metric witness in the scoreboard
  guard. `docs#36` adds the DesignCraft competitive audit (adjacent DTP
  studio, not a diagram competitor), and `docs#37` syncs DIM 0.2 Annex D
  wording with etassia-rs#124.

## Release train (2027-01-02, owner-specified versions)

- Released through repository workflows and registry-verified:
  etassia 0.1.6 (RubyGems), etassia-native 0.1.5 (RubyGems, five platform
  gems), etassia 0.2.4 (crates.io), elkr 0.2.2 (crates.io), etassia 0.1.4
  (PyPI, published-wheel audit passed on Linux/macOS/Windows), etassia 0.1.6
  (npm with provenance; latest tag verified).
- Python and TypeScript release binds ride the engine pin `0c24c64`
  (etassia 0.2.4: D2/Structurizr notations, detection parity and real-font
  metrics). etassia 0.2.4 and etassia-native 0.1.5 supersede the previous
  train's 0.2.3 / 0.1.4; elkr 0.2.2 supersedes 0.2.1.

## Still open

- No open correctness issues in the Etassia repositories; future releases
  remain owner-versioned.

## Validation snapshot

- Ruby CI: feature PR #606 merged at `fdb7b466` and release PR #605 at
  `2267eef0`; full-lane checks passed (coverage, lint/debt, conformance, docs,
  links, pins, toolchains, scoreboard baseline, native-runtime), with the
  coverage job green and local unit evidence of 22,757 examples, 0 failures,
  line coverage 99.51% and branch coverage 97.22%. The release workflow
  publishes etassia 0.1.6 from `2267eef0`.
- Rust CI: etassia-rs #129 merged `0c24c64` with `cargo test --workspace`
  green (1,950 golden cases, 0 mismatches); release-plz published etassia
  0.2.4 (`etassia-v0.2.4`). elkr 0.2.2 is published (`v0.2.2`). The native
  bump PR #131 merged `f1a2967` and the release workflow published
  etassia-native 0.1.5 (`v0.1.5`) after cross-builds and smoke tests passed.
- Docs CI: PR #39 validate green for the D2/Structurizr/architecture notation
  documentation; this gap report update rides the same branch.
- Binding CI: Python PR #27 merged `ca11fb4`; the PyPI 0.1.4 release passed
  its published-wheel audit on Linux, macOS and Windows. TypeScript PR #26
  merged `02d7bb8`; npm 0.1.6 published with provenance and is the latest tag.
  Both bindings pin engine commit `0c24c64`. Local parity: Python 35 passed,
  1 skipped; TypeScript 22 tests passed, including byte-identical output for
  all 1,950 golden cases (1,932 matched, 18 expected Unported fallbacks).
- Site: PR #35 merged `d204667`; the 2027-01-01 news-audit fixes (reader
  address and BlogPosting/BreadcrumbList JSON-LD) are live with Astro check,
  build, conformance check and tests green.

## Remaining work (ordered by impact)

1. **Release train** — done for 2027-01-02 (etassia 0.1.6, etassia-native
   0.1.5, etassia 0.2.4, elkr 0.2.2, etassia 0.1.4, etassia 0.1.6); future
   releases remain owner-versioned pending the owner's exact next versions.
2. **Future scope** — full complex-script shaping remains a product decision
   outside the closed issues; DesignCraft is covered as an adjacent
   publishing competitor in `DESIGNCRAFT_AUDIT.md`.
