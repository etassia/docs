# Diagnostics and resource limits

## Error wire contract

The C ABI, wasm and native bindings report failures as JSON objects:

```json
{"class":"ParseError","message":"Parse error at line 2, column 1: ...","line":2,"col":1}
```

- `class` identifies the failure category: `ParseError`, `DiagramTypeError`,
  `InvalidArgument`, `InvalidEncoding`, `LayoutError`, `RenderError`,
  `DimError`, `Unsupported`.
- `Unported` signals a diagram type or construct recognized by the engine but
  not ported to the Rust runtime; bindings map it to `Unported`/`UnportedError`
  so callers can fall back to the Ruby reference.
- `line` and `col` are 1-based when known, 0 otherwise.
- `LimitError` is returned when the source exceeds the deterministic 16 MiB
  default limit or the render option `max_source_bytes` (an integer in the FFI
  and wasm options JSON), keeping excessive inputs away from parsers and the DIM reader.

Ruby bindings expose the same taxonomy through `Etassia::Error` subclasses:
`Engine::DiagramTypeError`, `Engine::PipelineError`, `Parser::ParseError`,
`Layout::LayoutError`, `Renderer::RenderError`, `NotationRegistrationError`.

## Resource bounds

- Frontmatter YAML: nesting depth 256, alias walk 512, value count 10,000,
  numeric literal length 1,000; stack/allocation exhaustion is converted to a
  `PipelineError` rather than escaping as a non-StandardError.
- Markdown label parsing: emphasis markers 30, parseable length 10,000.
- Source text is treated as UTF-8; invalid byte sequences are normalized
  deterministically without raising from the Ruby renderer.
- Output is static SVG Tiny 1.2 with no script or foreignObject content.

Limits are enforced in the Ruby reference and mirrored by the deterministic
native paths; additional limit APIs for the C ABI are tracked by etassia#549 /
etassia-rs#92.
