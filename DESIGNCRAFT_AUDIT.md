# DesignCraft competitive audit — 2027-01-01

Source reviewed: `storytold/designcraft` checked out at `/Users/mulgogi/src/scratch-designcraft/designcraft`
(commit `f141dd4`, v0.21.0 docs updated through 2026-12-30), plus the
`fontist/fontisan-rs` `feat/designcraft-face-facts` port notes.

## What DesignCraft is

DesignCraft is ArtCraft's open-source (MIT/Apache-2.0) desktop publishing and
page-layout studio, explicitly targeting **Adobe InDesign 2026**:
`crates/doc` models spreads, pages, parents, stories and styles; `crates/fonts`
is a skrifa 0.47 + harfrust 0.13 text stack; `crates/compose` is a Knuth–Plass
paragraph composer with hyphenation, justification, frames, threads, columns,
tables, footnotes, CJK/Arabic handling and optical/metrics kerning; `crates/pdf`
exports PDF/X-4 / PDF/A-2b through Krilla; `crates/idml`, `crates/epub`,
`crates/pptx`, `crates/images`, `crates/ui-egui` and `crates/mcp` complete the
desktop/web application. It does not accept Mermaid, PlantUML, Graphviz DOT or
DIM, has no diagram layout engine, and its own format table marks **SVG export
as missing** (SVG is supported as placed/imported artwork only).

## Head-to-head

| Dimension | Etassia | DesignCraft | Result |
|---|---|---|---|
| Category | Deterministic diagram compiler for publishing pipelines | Desktop publishing / page-layout studio (InDesign alternative) | Different categories; overlapping only at publishing output |
| Diagram inputs | Mermaid (24 types), PlantUML (15 families), DOT (Graphviz 16.1.3 corpus), DIM 0.2 | None | **Etassia wins outright** |
| Deterministic byte output | Byte-identical SVG across Ruby, Rust, Python, TypeScript; version triple (document, layout engine, renderer) | No cross-runtime byte-identity contract documented; SIMD multithreaded raster renderer (vello_cpu); deterministic sample exists only inside tests | **Etassia wins outright** |
| Static SVG output | SVG Tiny 1.2, Metanorma `svg_conform` 1,725/1,725, accessibility metadata | No SVG export | **Etassia wins outright** |
| Coverage proof | 1,996 corpus cases, 1,601 oracle-valid, 1,588 passing against Mermaid 13.0.0; 1,588 layout-parity cases, 0 hard failures; 1,725 conformant SVG; DOT 15/15 goldens | Self-reported ~80% InDesign feature breadth, ~47% ready for real work; 0% of InDesign parity in several weighted areas; pre-alpha core-workflow gate fails | **Etassia has the stronger verified parity proof in its category** |
| Embedding | Ruby gem, Rust crates/C ABI/wasm, Python, TypeScript; no browser or JVM in build | Desktop app + WASM web app, CLI, MCP; no Ruby/Python/native library bindings documented | **Etassia wins for build-pipeline embedding** |
| Agent surface | `etassia-mcp` stdio JSON-RPC server; deterministic non-interactive render API | JSON control channel + MCP server driving an interactive editor | Tie on agent-native presence; different jobs |
| Typography | Per-glyph advances + GPOS/kern pairs and bold/italic faces generated from pinned fonts via fontisan; fixed-line labels; no complex shaping | HarfBuzz-class shaping (harfrust), Knuth–Plass composition, hyphenation, variable fonts, CJK/Arabic, optical kerning | **DesignCraft ahead** |
| Output formats | Static SVG (by design; PDF/PNG conversion belongs to the surrounding pipeline) | PDF/X-4, PDF/A-2b, EPUB 3, HTML, PNG/JPEG, PPTX export, IDML/INDD (via indd-utils) | **DesignCraft ahead in breadth** |
| Interactive editing / UI | Playground, MCP, CLI; no WYSIWYG editor | Full egui DTP editor across desktop and web | **DesignCraft ahead** |
| Security/quality gates | Rust workspace, deterministic rendering, corpus ratchets | `unsafe_code = "forbid"`, layer/asset/wasm gates, CI on every PR | Comparable rigor; both open source |

## Verdict

- **As a diagram compiler and publishing-pipeline component, Etassia beats
  DesignCraft outright.** DesignCraft cannot render any diagram notation,
  cannot emit SVG, and makes no cross-runtime byte-identity claim. Etassia's
  24 Mermaid types, 15 PlantUML families, DOT and DIM, four-runtime byte
  parity, version triple, SVG Tiny 1.2/Metanorma conformance and 1,588-case
  layout parity with zero hard failures have no counterpart in DesignCraft.
- **As a page-layout / DTP studio, DesignCraft is the deeper tool; Etassia is
  not trying to replace it.** DesignCraft's shaping/composition stack and
  PDF/EPUB/IDML/UI surface exceed Etassia's typography and output scope. It is
  complementary: Etassia can emit deterministic SVG figures that DesignCraft
  places as vector artwork.
- **Typography is the one real gap to keep closing.** DesignCraft's
  harfrust/skrifa + Knuth–Plass stack is ahead of Etassia's fixed-line
  metrics. The in-progress #518/#89 work (pinned fontist/fontisan generation,
  GPOS kerning, bold/italic faces shared Ruby/Rust) moves Etassia toward real
  font metrics; full complex shaping and line breaking remain separate scope.

Evidence commands used: `grep` over DesignCraft `README.md`, `docs/` and
`crates/` for diagram terms returned no matches; `docs/file-format-parity.md`
marks SVG export `✗`; `docs/target-app-parity.md` records ~47% readiness and
pre-alpha; Etassia figures read from `scoreboard/corpus.json`,
`scoreboard/layout-parity.json`, `scoreboard/conformance.json` and
`scoreboard/coverage.json` (oracle `mermaid 13.0.0`).
