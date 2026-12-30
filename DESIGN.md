# giqor design notes

These design notes explain why giqor keeps its retry lint report sorted, small and free of runtime dependencies.

Scope: retry lint for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
