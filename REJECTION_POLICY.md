# Input rejection and permissiveness policy

Etassia aims for deterministic, useful rendering of real-world diagram source.
Where an upstream oracle rejects a malformed source, Etassia may intentionally
accept it when the accepted form has an unambiguous, deterministic rendering.

## Policy

1. Syntax that cannot be interpreted is rejected with a typed error
   (`Etassia::Parser::ParseError`, `Etassia::Engine::DiagramTypeError` on the
   Ruby path; structured `{class,message,line,col}` JSON on the C ABI/wasm
   path).
2. Recoverable permissiveness is explicit: unsupported directives and unknown
   themeVariables keys are ignored rather than silently changing geometry, and
   Mermaid constructs accepted beyond the oracle are allowed where the model
   has a single deterministic meaning.
3. Unknown diagram types and unsupported PlantUML/Mermaid features are
   surfaced as `DiagramTypeError`/`Unported` so callers can fall back to the
   reference Ruby implementation.
4. Oracle-invalid corpus cases that Etassia renders are treated as documented
   intentional permissiveness, not silent mismatches; the corpus verdict file
   remains the source of truth for the per-type audit.
