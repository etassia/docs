# Etassia gap report — 2026-12-31

## Positioning

Mermaid 13.0.0 (2026-12-16) made DOM-free deterministic Node rendering
table stakes. Etassia's differentiated position is the deterministic
diagram compiler for publishing pipelines: cross-runtime byte identity
(Ruby, Rust, Python, TypeScript), a version triple, Mermaid + PlantUML +
DOT + DIM in one engine, SVG Tiny 1.2 / Metanorma conformance, and
accessible static SVG with no browser, JVM or JS evaluation in the render
path.

## Update — release train and issue closure (2027-01-01)

- Released and registry-verified: etassia 0.1.4 (RubyGems), etassia-native
  0.1.3 (RubyGems), etassia 0.2.2 (crates.io), etassia 0.1.2 (PyPI with
  audit), etassia 0.1.4 (npm). Ruby CI fast-lane/full-lane green on main
  `0bbeb76d`.
- Closed verified issues: #517 accessibility/links, #550 MCP + skill,
  #551 GitHub Action, #552 security posture, #554 PlantUML Python preprocessor,
  #557 `--dump-dim`, #558 SVG 2 readiness, #561 cross-runtime parity,
  #562 release readiness, #519/#545 directives/themes; binding and site
  issues docs#18, py#12/#13/#14, ts#11, site#25–#28.
- Closed #515 after generating 419 missing Mermaid reference SVGs, regenerating
  stale gantt/mindmap references, fixing C4 parameter ordering and state
  `accTitle`, and refreshing `scoreboard/layout-parity.json`: 1590 cases,
  0 hard failures, 176 analog cases.
- Closed #544 after upgrading the PlantUML oracle to 1.2026.10 with pinned
  Java 26.0.2/Graphviz 15.1.1, re-baking 288 verdicts, refreshing scoreboards
  and parity ledgers; PlantUML corpus now passes all oracle-valid cases across
  all 15 kinds.
- Closed #430 after clearing stale coverage-matrix gaps (flowchart-elk carried;
  no BPMN factory in the pinned 1.2026.10 jar).
- Closed #556 with opt-in SVG metadata (`data-etassia-svg-sha256` and
  `data-etassia-version-triple`) across Rust core/FFI/wasm, Ruby engine/CLI,
  Python and TypeScript wrappers, with tests and docs.
- Added documentation records for DOT subset (#497), rejection policy (#553),
  diagnostics/limits (#549), ELK layout lane decision (#546), MCP/Action
  workflows, and site MCP/DIM/migration/benchmarks pages plus playground
  verification metadata. Added TypeScript snapshot helpers and gzip bundle
  budget; updated site/TS benchmark snapshot vs Mermaid 13.0.0.

## Still open at this snapshot

- Mermaid 13 oracle re-pin and corpus rebake (#543).
- Real-font metrics via fontist/fontisan with kerning/bold/italic and shared
  Ruby/Rust tables (#518, etassia-rs #89).
- ELK lane golden parity/DIM layout coverage (#90), Rust DOT follow-up shared
  fixtures (#91), structured diagnostics/limits through C ABI/wasm (#92), and
  cargo-fuzz targets (#94).
- Graphviz 16.1.3 DOT/LML fidelity corpus (#555).
- Full benchmark re-baseline across the current reference-engine list (#547).

## Previously completed

- Native render options and version triple (etassia-rs #84/#86, etassia #538/#539, py #9/#10, ts #6/#7)
- PlantUML theme-aware rendering; theme font-size parity for flowchart/sequence
- Accessibility metadata, click/class anchors, PlantUML `[[url]]` link anchors
- Graphviz DOT subset notation across Ruby/Rust/Python/TS (#541, etassia-rs #87, py #11, ts #8)
- Basic Mermaid `theme` init directive handling (Ruby/Rust)
- ELK default placement decision documented (#540)
- Website restructured for USP, use cases, get-started, proof, conformance, accessibility, security and FAQ

## Open work (ordered by impact)

1. **Oracle freshness** — re-pin Mermaid to 13.0.0 and PlantUML to 1.2026.10; derive coverage gaps from oracles (#543, #544).
2. **Layout parity** — generate missing reference SVGs and close 11 geometry mismatches; add versioned ELK-default lane (#515, #546, etassia-rs #90).
3. **Real font metrics** — fontist/fontisan tables, kerning, bold/italic, CJK/emoji, shared Ruby/Rust metrics (#518, etassia-rs #89).
4. **Directives/themes** — Mermaid 13 theme families, themeVariables, fontFamily, look; PlantUML skinparams (#519, #545).
5. **PlantUML breadth** — archimate, chart, wireframe, regex, deployment, Chen EER, BPMN decision, Python preprocessor handling (#430, #554).
6. **DOT fidelity** — Graphviz 16.1.3 corpus, LML generated_dot fixtures, clusters/rank/HTML labels/ports (#497, #555, etassia-rs #91).
7. **Invalid-input parity** — 133 of 350 oracle-invalid cases still render (#553).
8. **Distribution/proof** — re-baselined benchmarks, determinism matrix, structured diagnostics/limits, MCP server + agent skill, GitHub Action, security/fuzz publication, opt-in version metadata, DIM dump (#547–#552, #556–#558 and binding/site/docs issues).
9. **Release** — no new package versions were released after these changes; release-plz PR #85 remains unmerged pending an owner-specified version decision.

## Validation snapshot

- Rust golden corpus: 1,923 cases byte-identical (prior to theme-directive golden updates; theme directive branches update four golden files and need CI confirmation).
- Ruby: unit/runtime/options/theme specs and RuboCop checks pass locally.
- Website: 18 pages build, astro check clean, svg/site conformance 16/16, 671 links, site tests 6/6.
- Cross-runtime CI for the latest engine commit (Python/TypeScript) is pending CI execution.
