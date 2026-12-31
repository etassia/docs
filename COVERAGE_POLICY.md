# Notation coverage policy

Etassia reports eligibility with an explicit vocabulary so a consumer can
decide before adopting a diagram type.

- **Carried**: the notation and diagram type are implemented and tested
  against the reference/scoreboard corpus.
- **Declined / Unported**: the engine detects the construct but does not
  render it natively; the Rust runtime returns the structured `Unported`
  condition and bindings fall back to the Ruby reference where available.
- **Reference-gap**: the oracle has a case but the reference SVG/fixture is
  missing (tracked by layout-parity scoreboard completeness).

## Rules

1. Scoreboards (`scoreboard/corpus.json`, `plantuml.json`,
   `conformance.json`, `layout-parity.json`) record the oracle/tool
   version used to produce them.
2. Coverage lists must be **derived from the oracle** when refreshed;
   hard-coded "uncarried" lists are a temporary bridge and must not
   under-report gaps.
3. A diagram type moves from declined to carried only with reference
   corpus evidence and byte-parity tests in the runtimes that claim it.
4. Oracle re-pinning is a versioned maintenance change: re-bake verdicts
   and deltas deliberately, recording the new oracle release date and
   version.
5. Unsupported syntax must fail or return Unported explicitly rather than
   silently rendering a visually approximate result.
