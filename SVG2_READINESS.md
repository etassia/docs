# SVG 2 readiness assessment

Etassia emits static **SVG Tiny 1.2** (`version="1.2" baseProfile="tiny"`),
validated against the Metanorma `svg_conform` profile. SVG 2 is a W3C
Candidate Recommendation snapshot (2026-10-06), not yet a Recommendation.

## Current output vs SVG 2 CR

| Area | Etassia today | SVG 2 CR relevance |
|---|---|---|
| Document root | `version="1.2" baseProfile="tiny"`, XML namespaces, `role="img"` | SVG 2 drops `version`/`baseProfile` requirements; keeping them is backward compatible with Tiny 1.2 consumers and conformance checks. |
| Text | `<text>`/`<tspan>` presentation attributes, plain text labels | Compatible; Etassia does not depend on `foreignObject` or HTML layout. |
| Geometry | `rect`, `circle`, `ellipse`, `line`, `path`, `polygon`, `polyline` | Stable SVG 2 shapes; no new geometry features required. |
| Links | `<a href="...">` wrapping figures/text | SVG 2 supports `href`; nested links/`target` behavior at risk in early CR; Etassia emits one link per wrapped element. |
| Accessibility | `role="img"`, ARIA refs, single `<title id>`/`<desc id>` | SVG 2 allows multiple title/desc; Etassia emits one each. SVG-AAM/Graphics-ARIA remain Working Drafts, so no draft-conformance claim is made. |
| Styling | Presentation attributes only; no scripts, no external CSS required | Stable; avoids SVG 2 CSS animation risks. |
| Optional effects | No `vector-effect`, no CSS transforms, no filters by default | Not required for current output. |

## Decision

1. Keep SVG Tiny 1.2 as the byte-stable default output and conformance
   baseline. SVG 2 is not a Recommendation yet and its at-risk features are
   not needed by the current renderer.
2. If an SVG 2 output mode is added later, it must be an explicit versioned
   option/triple change, not a silent change to existing bytes.
3. Track SVG 2 CR promotion and SVG-AAM status; revisit multiple
   `title`/`desc` and nested link behavior when the specs advance.

## References

- W3C SVG 2 Candidate Recommendation Snapshot (2026-10-06)
- W3C SVG-AAM 1.0 Working Draft (2026-10-21)
- WCAG 2.2 AA (ISO/IEC 40500:2025) / EN 301 549 V4.1.1
- PDF/UA-2 (ISO 14289-2:2024) for tagged PDF pipelines
