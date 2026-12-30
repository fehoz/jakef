# fuhos design notes

These design notes explain why fuhos keeps its auth fix report sorted, small and free of runtime dependencies.

Scope: auth fix for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
