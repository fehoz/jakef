# nacoc design notes

These design notes explain why nacoc keeps its auth scan report sorted, small and free of runtime dependencies.

Goals: auth scan for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names are case-insensitive but some proxies still mangle them, so the parser treats that case explicitly.
