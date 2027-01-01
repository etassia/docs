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

## Release train (2027-01-01, owner-specified versions)

- Released through repository workflows and registry-verified:
  etassia 0.1.5 (RubyGems), etassia-native 0.1.4 (RubyGems, five platform
  gems), etassia 0.2.3 (crates.io), elkr 0.2.1 (crates.io), etassia 0.1.3
  (PyPI, published-wheel audit passed on Linux/macOS/Windows), etassia 0.1.5
  (npm with provenance; latest tag verified).
- Python and TypeScript release binds ride the engine pin `5f4829f` (DIM 0.2
  label/anchor fixes included) and their version-triple expectations were
  updated from DIM 0.1 to 0.2.

## Still open

- No open correctness issues in the Etassia repositories; future releases
  remain owner-versioned.

## Validation snapshot

- Ruby CI: green through the release train — main `8d63d54` fast-lane and
  full-lane success (unit matrix, coverage floor, lint/debt, conformance,
  docs, links, pins, toolchains, native-runtime), plus release workflow
  preflight and publish success.
- Rust CI: `cargo test --workspace` green on main `887c553`; golden parity for
  all corpus cases, 15 DOT goldens byte-identical, DIM 0.2 tests green;
  release-plz published etassia 0.2.3 and elkr 0.2.1.
- Docs CI: validate green through `5475fd1` (DIM 0.2 spec/schema and DOT
  fidelity docs).
- Binding CI: Python main `c1131e4` and TypeScript main `2740f9e` green;
  Python published-wheel audit and npm smoke matrix passed; native gem smoke
  passed on Linux and macOS.
- Determinism/version triple and opt-in SVG metadata are implemented across
  Ruby, Rust core/FFI/wasm, Python and TypeScript with local parity tests.

## Remaining work (ordered by impact)

1. **Release train** — done for 2027-01-01 (0.1.5 / 0.1.4 / 0.2.3 / 0.1.3 /
   0.1.5 / 0.2.1); future releases remain owner-versioned pending the owner's
   exact next versions.
2. **Future scope** — D2/Structurizr input parity and full complex-script
   shaping remain product decisions outside the closed issues; DesignCraft is
   covered as an adjacent publishing competitor in `DESIGNCRAFT_AUDIT.md`.
