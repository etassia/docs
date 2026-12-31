# DIM 0.1 conformance and emitters

Every JSON document under `dim/examples/` is validated against
`dim/dim-0.1.schema.json` in CI. The examples demonstrate the expected
emitter shapes for the major model families:

| Example | Notation | Model family |
|---|---|---|
| `flowchart-as-dim.json` | `generic` | generic graph / flowchart |
| `json-schema-as-dim.json` | `json-schema` | JSON Schema definitions/objects |
| `uml-class-as-dim.json` | `uml-class` | UML class / generalization view |
| `express-as-dim.json` | `express-g` | EXPRESS entity hierarchy |
| `c4-container-as-dim.json` | `c4` | C4 container/component view |

## Emitter rules

1. Emit `dim: "0.1"` and a lowercase `notation` family id.
2. Keep semantic content in node `content` blocks (`title`, `member`,
   `stereotype`, `note`); do not emit positions — layout is computed.
3. Express edge intent with the schema `style` enum (`association`,
   `generalization`, `composition`, `dependency`, `reference`).
4. Keep figure accessibility/intent metadata beside the DIM content blocks
   so publishing pipelines can map it into semantic document XML.
5. Use `layoutOptions` only for documented ELK options; unknown keys are
   rejected by the engine rather than silently ignored.

## Conformance tests

- Schema: JSON Schema draft-07 validation over every example.
- Engine: `crates/etassia-dim/tests/render.rs` in etassia-rs renders a
  representative document and rejects unsupported versions.
- Emitter round-trip: each model tool's fixture should validate against the
  schema before being handed to the native DIM renderer.
