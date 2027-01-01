# The Etassia version triple

A rendered diagram is reproducible within one **version triple**:

| Member | Meaning | Example |
|---|---|---|
| document | DIM document/interchange version the engine speaks (`0.2`; DIM 0.1 documents remain accepted and render byte-identically) | `0.2` |
| layout_engine | layout crate and algorithm used for placement/routing | `elkr`, `0.2.0`, `layered` |
| renderer | rendering engine version and runtime that produced the bytes | `etassia`, `0.2.1`, `rust` |

The Rust and wasm ABI exports `etassia_version` (alias
`etassia_version_triple`) returning compact JSON with flat fields and a
nested `triple` object. The Ruby reference exposes `Etassia::VersionTriple`,
`Etassia::Runtime.version_triple`, and prints the triple from
`etassia version`. Python and TypeScript bindings expose the same query.

## Rules

1. **A change to any member is a rendering change.** It requires a new
   renderer, layout or document version in the triple. DIM 0.2 is a
   document-version change: the triple reports document `0.2`, while
   0.1 documents remain accepted and render byte-identically through the
   0.1 renderer (`dim/SPEC.md` §2.1 and §4).
2. **Byte identity holds within one triple on one platform.** Host libm
   behavior can move coordinates between macOS, Linux and Windows; the
   platform is part of a pinned build environment.
3. **Pin the triple and the source.** When the source and triple are
   unchanged, a rebuild is expected to produce the same SVG bytes (the
   golden corpus and conformance scoreboards enforce this in CI).
4. **Do not silently change bytes.** An ELK-default lane or font-metric
   change must be introduced as a versioned rendering change, not as a
   drop-in edit inside an existing triple.
5. **Report the triple with artifacts.** Pipelines can record the JSON
   beside a generated SVG or manifest. Embedding the triple/hash in the
   SVG itself is opt-in so default byte output stays stable.

Relation to reproducible-build conventions: the triple is the
diagram-domain counterpart to pinning tool versions and timestamps; a
pipeline may additionally set `SOURCE_DATE_EPOCH` and pin both the engine
package and the layout/docs versions.

## Opt-in SVG metadata

All runtimes accept an opt-in `metadata: true` render option (Ruby
`Engine#render` / `etassia render --metadata`, Rust `RenderOptions`,
FFI/wasm options JSON, Python `render(options={"metadata": True})`,
TypeScript `renderWithOptions(..., { metadata: true })`). It injects two
root `<svg>` attributes:

- `data-etassia-svg-sha256` — hex SHA-256 of the SVG bytes before injection;
- `data-etassia-version-triple` — XML-escaped compact JSON version triple.

Default rendering (flag omitted/false) is unchanged byte-for-byte. The
attributes are computed from the same pre-injection SVG and triple reported by
`etassia_version`, so the embedded hash verifies the drawing and provenance.
