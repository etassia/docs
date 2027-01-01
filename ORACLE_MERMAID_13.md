# Mermaid 13 oracle

The Mermaid corpus oracle is pinned to **Mermaid 13.0.0** and runs through its
DOM-free deterministic Node renderer. `package.json` carries `mermaid@13.0.0`
and `@fontsource/noto-sans`; `@mermaid-js/mermaid-cli` and `puppeteer` are no
longer dependencies. `scripts/mermaid_oracle.mjs` wraps `mermaid.render` (with
the pinned Noto Sans config and deterministic mode) behind the `-i`/`-o` CLI
the Ruby tooling already used; `config/mermaid-oracle.yml` pins
node 22.23.1 / npm 10.9.8 / mermaid 13.0.0 plus the font files, and the
`oracle-toolchain` CI job runs `npm ci`, `npm run oracle:check` and
`npm run oracle:canary` with no Chromium sandbox flag.

## Re-baked artifacts

- `spec/mermaid/oracle-verdicts.yml` (346 rows) and
  `spec/mermaid/corpus-verdicts.yml`: valid 1601, invalid 339, artifact 56,
  unknown 0 (previously valid 1590, invalid 350).
- `scoreboard/corpus.json`, `scoreboard/layout-parity.json`,
  `scoreboard/coverage.json`: every row/object records
  `"oracle": "mermaid 13.0.0"`.
- `spec/fixtures_mermaid/flowchart/flow_text_spec-0b25e2d1.svg` was generated
  with the new oracle and recorded in `reference-provenance.json`; layout
  parity re-recorded 1588 cases, 0 hard failures, 176 analog cases.
- `docs/COVERAGE.md` and `docs/_pages/compatibility.adoc` were regenerated.

## Deltas

- 14 cases moved from oracle-invalid to oracle-valid: C4 link/sprite/tags (6),
  class-diagram custom text labels (6), flowchart `flow-text` (1), and one
  radar case (1).
- 3 `error` diagram cases moved from oracle-valid to oracle-invalid: Mermaid
  13 no longer ships the `error` diagram type, so its corpus sources are
  outside the Mermaid 13 oracle surface. Etassia still renders the type.
- Newly introduced Mermaid 13 types not carried by the notation are triaged as
  declined reference gaps in the coverage matrix: `agentflow`, `cynefin`,
  `eventmodeling`, `ishikawa`, `json`, `railroad`, `treeview`, `usecase`,
  `venn`, `wardley`, `zenuml`.
