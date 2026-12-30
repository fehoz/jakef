# muzak design notes

These design notes explain why muzak keeps its keepalive watch report sorted, small and free of runtime dependencies.

Scope: keepalive watch for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
