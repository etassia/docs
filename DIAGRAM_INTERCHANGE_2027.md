# Diagram interchange in 2027

DIM 0.1 and DIM 0.2 are Etassia's interchange boundary between
model-holding tools (XML Schema, JSON Schema, UML/XMI, EXPRESS) and
deterministic layout + SVG rendering. It is intentionally a declarative
graph of nodes with content blocks and edges with semantic styles, carried
as an ELK JSON superset; positions are computed, never carried. DIM 0.2 is
additive over 0.1 (0.1 documents remain accepted unchanged) and adds the
formation vocabulary ISO 10303-11 Annex D EXPRESS-G needs: node shapes,
line and endpoint styles, positioned labels, links and document metadata.

## Relationship to other formats

- **OMG DI / DD / BPMN DI**: diagram *exchange* formats that carry
  presentation geometry and tool-specific appearance for round-tripping.
  DIM deliberately does not carry positions or canvas state; it is a
  compiler IR for rendering from a model.
- **GraphML**: a general property-graph exchange format. DIM narrows to
  diagram semantics (content roles, edge intent, layout options).
- **JSON Canvas / editable canvas formats**: hand-authored boards and
  spatial documents. Etassia is not a canvas editor; its output is static
  ink, not an editable canvas.
- **SysML v2 views**: model views with definitions and usages. DIM does
  not replace the model; an emitter projects a view to DIM and the engine
  owns layout and SVG. Layout stabilisation across model versions remains
  the emitter/engine contract.
- **Graphviz DOT**: a text notation, not a model interchange. Etassia
  accepts a documented DOT subset as a notation and does not reimplement
  Graphviz layout algorithms.

## What DIM is not

Not a canvas format, not an ELK JSON-only document, not a model-repository
format, and not a claim of OMG DI conformance. The JSON Schema and
examples live in [dim/](dim/); the emitter guide is
[emitter-guide.md](emitter-guide.md).
