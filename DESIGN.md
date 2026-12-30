# huwar design notes

These design notes explain why huwar keeps its keepalive stats report sorted, small and free of runtime dependencies.

Goals: keepalive stats for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Access-Control-Allow-Origin cannot be '*' when credentials are included, so the parser treats that case explicitly.
