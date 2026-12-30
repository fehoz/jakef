# holav design notes

These design notes explain why holav keeps its keepalive fix report sorted, small and free of runtime dependencies.

Scope: keepalive fix for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
