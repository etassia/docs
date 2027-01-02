# The Etassia architecture

## The vision

Etassia exists so that every formation a person can describe — as diagram
text or as a model — can be drawn as a diagram: laid out by deterministic
engines, rendered to the same bytes on every runtime, and reproducible for
as long as the source survives.

Mermaid, PlantUML, Graphviz DOT, D2, Structurizr and model-derived DIM are
the syntax families the engine carries today. They are instances, not the
definition. The definition is the layer beneath them, and this document
describes that layer.

## The pipeline

Every diagram, whatever its origin, travels the same road:

```
 source text                model (XSD, JSON Schema, UML, EXPRESS)
      |                            |
      v                            v
 notation registry           model tool (LutaML gem or expressir) emits DIM
 (claim + parse per family)        |
      |                            |
      +------------+---------------+
                   v
        Diagram Interchange Model (DIM)
                   |
                   v
        layout engine (elkr: ELK algorithms in Rust)
                   |
                   v
        renderer (per-kind ink: nodes, edges, markers, labels)
                   |
                   v
        SVG bytes, identical on every runtime
```

The stages are held together by one contract: **the same input, at the same
versions of every stage, always produces the same bytes.** The engine
reports the version triple that produced a drawing — (document, layout
engine, renderer) — and the byte-identity guarantee holds within one
triple. A change to any member of the triple is a rendering change and is
released as such.

## The four layers

### 1. The notation registry — syntax families are plug-ins

The registry is the engine's front door. A notation is any object that
claims a source, parses it, and names the diagram types it carries; the
Mermaid, PlantUML, Graphviz DOT, D2 and Structurizr families are members,
and a new family is a registration rather than a change to the engine.
Text families are parsed by the engine's own grammar artifacts (compiled
ahead of time and checksummed, so parsing does not drift between
deployments). Mermaid and PlantUML run through their grammar-backed
parsers; the DOT, D2 and Structurizr notations translate their supported
subsets onto the deterministic flowchart, sequence and C4 engines,
documenting each subset rather than claiming the upstream layout
algorithms. PlantUML and the translating notations ship as
registration-level notations and are available through the Ruby reference
and the Rust runtime.

Model-derived diagrams do not enter as parsers. The authoritative parser
of a schema family stays where the model lives — lutaml-xsd for XML
Schema, lutaml-jsonschema for JSON Schema, ea for UML/XMI, expressir
for EXPRESS — and the tool that holds the model emits a DIM document
(section 2). Etassia stays parser-thin by design: two parsers claiming the
same standard would be two opportunities to disagree. EXPRESS-G (ISO
10303-11 Annex D) is emitted by expressir through the DIM 0.2 formation
vocabulary (expressir#1055 entity level, expressir#1056 schema level and
pages; `dim/examples/express-as-dim.json`).

### 2. The Diagram Interchange Model — the boundary

DIM (specified in [dim/SPEC.md](dim/SPEC.md), schemas in
[dim/dim-0.1.schema.json](dim/dim-0.1.schema.json) and
[dim/dim-0.2.schema.json](dim/dim-0.2.schema.json)) is the engine's
interchange surface: a declarative graph — nodes with content, edges with
semantic intent — as an ELK JSON superset. DIM 0.2 is additive over 0.1:
0.1 documents remain accepted and render byte-identically, while 0.2 adds
the formation vocabulary (node shapes, line and endpoint styles,
positioned labels, links, document metadata) that EXPRESS-G and other
standards-shaped notations need. It is the compiler-IR pattern applied to
diagrams: frontends (text notations, model-tool emitters) target one IR;
the backend (layout + render) evolves independently of all of them. The
emitter guide ([emitter-guide.md](emitter-guide.md)) walks through a
schema-to-DIM conversion step by step.

### 3. The layout engine — elkr

Layout is its own engine, not a private helper: [etassia/elkr](https://github.com/etassia/elkr)
is a Rust implementation of the Eclipse Layout Kernel algorithms, ported
from the pure-Ruby metanorma/elkrb. elkr 0.2.0 carries all fifteen
algorithms, ports, hierarchical nested graphs, per-edge orthogonal routing,
the edge label pass and the DIM adapter. Layout is deterministic by
construction and versioned with the engine, because the position of every
node belongs to the reproducibility contract as much as the stroke of
every edge.

The DIM lane lays out through elkr. The text notations keep their own
in-crate `elk` port of the elkrb 2.0.1 layered paths
(`crates/etassia/src/elk` in etassia-rs), because the bytes those paths
produce are pinned by the golden corpus; the duplication is deliberate
and bounded to the layered paths the text lanes exercise. New layout
features — ports, nested graphs, orthogonal routing, edge labels — land
in elkr and reach the engine through the DIM lane first.

`layout_engine` defaults to `:grid` for every diagram type. The
mermaid-cli reference corpus and the golden byte-parity corpus are
recorded against the default pipeline, so changing a default would change
every golden; ELK placement is opt-in via `layout_engine: :elk` for the
layouts implementing `placement=` (`flowchart`, `class_diagram`,
`state_diagram`, `er_diagram`, `architecture`, `requirement`,
`user_journey`, `c4`). A future ELK-default lane must enter as a versioned
layout change in the version triple rather than silently moving bytes
inside an existing triple.

### 4. The delivery boundary — one ABI, every runtime

The engine exposes one C ABI: `etassia_render` (with an optional JSON
render-options argument for notation, theme, layout engine, today and
verbose), `etassia_detect`, `etassia_free`, `etassia_render_dim` for DIM
documents, and `etassia_version` / `etassia_version_triple` for the version
triple. Ruby reaches it through platform builds of the `etassia` gem, Python
through ctypes, JavaScript through WebAssembly (exports include
`etassia_render_options`, `etassia_version`, `etassia_version_triple`),
Rust through the crate. Every runtime is first-class; no ecosystem is asked
to keep a JavaScript or Java sidecar alive to draw a diagram. Renderers
emit static SVG Tiny 1.2 (`version="1.2" baseProfile="tiny"`) with
accessibility metadata (`role="img"`, ARIA references, `<title>`/`<desc>`
from `accTitle`/`accDescr`) and href anchors for Mermaid click/link actions
and PlantUML `[[url]]` link text; callbacks are never executed.

The version triple contract is specified in
[VERSION_TRIPLE.md](VERSION_TRIPLE.md); the 2027 diagram-interchange
positioning is in [DIAGRAM_INTERCHANGE_2027.md](DIAGRAM_INTERCHANGE_2027.md)
and the notation coverage policy in [COVERAGE_POLICY.md](COVERAGE_POLICY.md).

## The repository map

| Repository | Layer | What lives there |
|---|---|---|
| etassia/etassia | reference | The pure-Ruby reference implementation; every release is validated against it |
| etassia/etassia-grammar | notation | The grammar sources, compiled to the checksummed parse artifacts |
| etassia/etassia-rs | engine | The Rust runtime, the notation registry, `etassia-dim`, the C ABI (`etassia-ffi`), the wasm build, and the DIM specification's working copy |
| etassia/elkr | layout | The ELK layout algorithms in Rust |
| etassia/etassia-py | delivery | The Python package (ctypes over the ABI) |
| etassia/etassia-ts | delivery | The npm package (WebAssembly over the ABI) |
| etassia/etassia.github.io | site | www.etassia.org, with the playground running the wasm build |
| etassia/docs | documents | This repository: specifications and architecture |
| claricle/svgpng | adjacent | SVG-to-PNG rasterization with the same provenance discipline |

## What the vision deliberately excludes

Etassia is not a canvas editor: the input is text or a model, and the
output is ink. It does not chase novel layout for its own sake: layout
algorithms serve stability, because a layout that changes between versions
breaks the contract. And it does not silently reimplement every legacy
quirk of incumbent tools: parity is claimed only where a corpus proves it,
diagram type by diagram type.
