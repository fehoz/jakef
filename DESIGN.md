# mojac design notes

These design notes explain why mojac keeps its retry map report sorted, small and free of runtime dependencies.

Scope: retry map for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
