# The emitter guide: drawing a model through Etassia

A model tool — a schema documentation generator, a UML repository browser, a
standards pipeline — draws through Etassia in three steps: it walks its own
object model, emits a DIM document, and hands the document to the engine.
The tool keeps its parser; the engine does the layout and the ink. This
guide walks the middle step, the DIM emission, with a small XML Schema as
the worked example.

## Step 1: walk the model, not the file

The emitter reads the model it already holds. For an XML Schema corpus that
is the Schema Object Model of lutaml-xsd; for a UML repository it is the
XMI model of ea; for EXPRESS it is expressir (lutaml-express is archived and
its parser delegates to Expressir::Express::Parser). The
emitter never reads the raw `.xsd`/`.xmi`/`.exp` file itself, because the
model has already resolved the semantics the file only implies — includes,
redefinitions, type unification.

## Step 2: decide the formation

A diagram is a decision about what deserves to be in the drawing. The
worked example below draws the type graph of one complex type: the type
itself as a node with its members as content blocks, the types it derives
from and references as further nodes, and the references as edges. The same
discipline applies to every family: the emitter answers which nodes, which
edges, and which layout direction tells the story — `DOWN` for type
hierarchies, `RIGHT` for message flows.

## Step 3: emit DIM

Each model element becomes a DIM node with `content` blocks; each
relationship becomes an edge with a semantic `style` (DIM 0.1) and, when
the drawn formation needs it, the DIM 0.2 formation members — node
`shape`/`stroke`/`bars`/`frame`/`divider`, edge `line`/`ends`, positioned
`labels`, and `link`. The document carries the `dim` version, the
`notation` identifier of the family, optional `title`/`description`
metadata (DIM 0.2), and the layout options. New emitters emit `dim: "0.2"`
when they use the 0.2 vocabulary; DIM 0.1 documents remain accepted and
render byte-identically. The engine computes every position; the emitter
never sets an `x` or a `y`.

### The worked example

The source schema:

```xml
<xs:complexType name="AddressType">
  <xs:sequence>
    <xs:element name="street" type="xs:string"/>
    <xs:element name="city" type="xs:string"/>
  </xs:sequence>
</xs:complexType>

<xs:complexType name="PersonType">
  <xs:sequence>
    <xs:element name="name" type="xs:string"/>
    <xs:element name="address" type="AddressType"/>
  </xs:sequence>
</xs:complexType>
```

The DIM document the emitter produces (a DIM 0.1 document — still valid
and rendered byte-identically; a DIM 0.2 emitter stamps `"dim": "0.2"` and
may add the formation vocabulary below):

```json
{
  "dim": "0.1",
  "notation": "xsd",
  "graph": {
    "id": "root",
    "layoutOptions": { "elk.algorithm": "layered", "elk.direction": "DOWN" },
    "children": [
      {
        "id": "type-PersonType",
        "width": 200, "height": 110,
        "content": [
          { "kind": "label", "text": "PersonType", "role": "title" },
          { "kind": "label", "text": "name: xs:string", "role": "member" },
          { "kind": "label", "text": "address: AddressType", "role": "member" }
        ]
      },
      {
        "id": "type-AddressType",
        "width": 200, "height": 110,
        "content": [
          { "kind": "label", "text": "AddressType", "role": "title" },
          { "kind": "label", "text": "street: xs:string", "role": "member" },
          { "kind": "label", "text": "city: xs:string", "role": "member" }
        ]
      },
      {
        "id": "type-xs-string",
        "width": 160, "height": 50,
        "content": [
          { "kind": "label", "text": "xs:string", "role": "title" }
        ]
      }
    ],
    "edges": [
      {
        "id": "ref-person-address",
        "sources": ["type-PersonType"], "targets": ["type-AddressType"],
        "style": "association",
        "label": { "text": "address" }
      },
      {
        "id": "ref-address-street",
        "sources": ["type-AddressType"], "targets": ["type-xs-string"],
        "style": "reference"
      },
      {
        "id": "ref-address-city",
        "sources": ["type-AddressType"], "targets": ["type-xs-string"],
        "style": "reference"
      }
    ]
  }
}
```

## The DIM 0.2 formation vocabulary

DIM 0.1 can express boxes and five semantic edge styles; ISO 10303-11
Annex D (EXPRESS-G) needs more drawing formations, and DIM 0.2 adds
generic ones (specified in `dim/SPEC.md` §3.4–3.7). They name what is
drawn, never a parser type or a pixel value. The complete vocabulary is
short:

| Where | Member | Values (default first unless noted) |
|---|---|---|
| Node | `shape` | `"rect"` (default), `"rounded"`, `"ellipse"` |
| Node | `stroke` | `"solid"` (default), `"dashed"` |
| Node | `bars` | `"none"` (default), `"left"`, `"right"` — double vertical rule inside the edge |
| Node | `frame` | `"none"` (default), `"solid"`, `"dashed"` — enclosing rectangular frame |
| Node | `divider` | boolean (default `false`) — header rule, first content line above it |
| Node, edge | `link` | `{ "href", "title"?, "target"? }` — wraps the ink in `<a href>` |
| Edge | `line` | `"solid"` (default), `"dashed"`, `"thick"` |
| Edge | `ends` | `{ "source"?, "target"? }` with `"none"` (omitted), `"open-circle"`, `"open-arrow"`; supersedes `style`-derived markers |
| Edge | `labels[]` | `{ "text", "placement": "source"\|"middle"\|"target" or 0.0–1.0, "side": "above"\|"below"\|"left"\|"right", "offset"?, "role"?, "width"?, "height"? }` |
| Document | `title`, `description` | optional strings → `<title>` and `<desc>` of the root `<svg>` |

`style` and `label` remain for notation-neutral intent and DIM 0.1
compatibility. The EXPRESS-G mapping — entity and type boxes via
`stroke`/`bars`, subtype-constraint ellipse, schema header via `divider`,
page reference via `rounded`, inter-schema reference via `rounded` +
`frame`, attribute/subtype lines via `line` + `ends`, role/cardinality/
inverse markers via `labels` — is tabulated field by field in
`dim/SPEC.md` §3.4–3.6, and exercised in
`dim/examples/express-as-dim.json`. Endpoint glyphs are drawn as SVG
primitives; DIM 0.2 output must pass the SVG Tiny 1.2 / RFC 7996 profile
(`dim/SPEC.md` §6).

## Step 4: hand it to the engine

The engine consumes the document over its C ABI as
`etassia_render_dim`, or through the `dim` notation of the registry. The
call returns the SVG, and the drawing is a function of the document and the
engine's version triple — the same document always draws the same bytes, so
the tool can pin, diff, and republish its diagrams like any other build
artifact.

Two of the pieces in this guide already exist as code. The
`Etassia::Dim` module in the [etassia](https://github.com/etassia/etassia)
gem is the DIM 0.2 model on lutaml (the gem formerly named lutaml-model):
it reads DIM 0.1 documents unchanged, builds DIM 0.2 documents by default
when given the new formation fields, and `render` serializes the document
and hands it to the native engine. And the emitters are real:
`Lutaml::Xsd::DimExporter` in
[lutaml-xsd](https://github.com/lutaml/lutaml-xsd) walks a parsed schema
and produces the DIM 0.1 document this guide describes; EXPRESS-G is owned
by expressir (`Expressir::Express::ExpressgExporter`, with the DIM 0.2
Annex D emitter tracked in expressir#1055 and schema-level/page diagrams
in expressir#1056).

## Accessibility metadata and figure semantics

DIM content blocks describe what a node shows (`title`, `member`,
`stereotype`, `note`) and the engine renders accessible static SVG:
`role="img"` on the document, ARIA references when title/description are
present, and `<title>`/`<desc>` children. DIM 0.2 carries the accessible
name and description explicitly as document `title` and `description`
(rendered as `<title>` and `<desc>`). The renderer selects `role="img"`
deliberately: a static figure has one accessible name and description,
which matches how standards documents and PDF pipelines consume figures;
it flattens child shapes for assistive technology, so
explorable/interactive diagrams are a different contract.

Emitters should carry accessible names and descriptions through the
document `title`/`description` members (DIM 0.2) and the figure
metadata/title path rather than injecting raw SVG or HTML. Link metadata
is emitted as href anchors for Mermaid click/link actions, PlantUML
`[[url]]` link text, and DIM 0.2 `link` objects on nodes and edges;
callbacks are never executed. Keep figure metadata alongside the DIM
content blocks so publishing pipelines can map it into document semantic
XML.

## The styling boundary

The emitter carries no colors, fonts, or pixel choices. The semantic edge
styles (`association`, `generalization`, `composition`, `dependency`,
`reference`), the DIM 0.2 formation vocabulary (`shape`, `stroke`,
`bars`, `frame`, `divider`, `line`, `ends`, label `side`) and the content
roles (`title`, `member`, `stereotype`, `note`) are the entire styling
vocabulary, and the renderer maps them to its theme. One document
therefore draws consistently in every theme, and a theme change never
touches an emitter.
