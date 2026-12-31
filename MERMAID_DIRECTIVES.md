# Mermaid directives and configuration

Etassia reads the Mermaid preamble using the same split as `Etassia::Source.split`:
YAML frontmatter, `%%{init: ...}%%` directives, and `%%` comments before the
diagram body. This page states what the engine honors and what it deliberately
ignores so a pipeline can pin expected behaviour.

## Supported today

| Setting | Where | Behaviour |
|---|---|---|
| `title` | frontmatter | Rendered title, with Etassia's normal frontmatter validation. |
| `config.layout` | frontmatter | `elk` selects ELK placement where the diagram type supports `source_placement=`; explicit `layout_engine: :grid` overrides. |
| `theme` | `%%{init: ...}%%` or frontmatter `config.theme` | Built-in names `default`, `base`, `dark`, `light`, `high_contrast`, plus Mermaid 13 aliases (`neo`, `classic`, `neutral`, `forest`, `redux*`, `auto`, and dark variants); explicit render `theme:` overrides. |
| `fontFamily` | `%%{init: ...}%%` (top level or under `config`) | Overrides the render theme's typography font family for that render; the registry theme is not mutated. Class-diagram `fontFamily` retains its existing dedicated path. |
| `themeVariables` | `%%{init: ...}%%` | Common color keys map onto the per-render theme clone: `primaryColor`/`mainBkg` → node fill, `primaryTextColor`/`textColor` → label text, `lineColor` → edge stroke, `primaryBorderColor`/`nodeBorder` → node stroke, `secondaryColor` → surface, `tertiaryColor` → surface variant, `background`/`edgeLabelBackground` → background, `noteBkgColor` → note fill, `clusterBkg` → group background, `clusterBorder` → border, `titleColor`/`titleTextColor` → title text. |
| `wrap` | `%%{init: ...}%%` / `%%{wrap}%%` | Sequence-diagram text wrapping. |
| `mainBranchName` | `%%{init: ...}%%` (`gitGraph`) | Git graph main branch naming. |

## Deliberately unsupported / bounded

- **`look`** (`handDrawn` / sketch rendering): Etassia's renderers emit static
  SVG Tiny 1.2 with the current theme families; hand-drawn stroke effects are
  not implemented and the setting is ignored rather than silently changing
  colors.
- **Unlisted `themeVariables`**: only the keys in the table above are mapped.
  Others are ignored; consumers needing arbitrary palettes should pass a
  custom Etassia theme (`theme:` hash/theme object) or extend the mapping.
- **Mermaid 13 theme families** (`neo`, `neo-dark`, `classic`, `redux*`, `auto`):
  mapped to the closest Etassia built-in palette (`default`, `dark`, `light`)
  or `high_contrast` for `high_contrast`; the mapping is intentionally
  lossless only at palette granularity.
- **PlantUML preprocessor/theme constructs**: PlantUML skinparams and its
  Python preprocessor are separate notation workstreams, not Mermaid
  directives.
- **Arbitrary HTML/CSS in labels**: Etassia does not evaluate HTML or CSS;
  labels are measured and emitted as SVG text.

## Validation

Directive cases participate in the golden corpus where they are valid Mermaid
sources; Ruby and Rust directive parsing is covered by `theme_config_spec.rb`,
the Rust directive unit tests and the four theme directive golden SVGs shared
by Ruby, Rust, Python and TypeScript. Unsupported keys (including `look`) are
ignored rather than changing colors or geometry; corpus/reference parity for
the larger Mermaid 13 directive surface is tracked by #543.
