# fuqev design notes

These design notes explain why fuqev keeps its cookie lint report sorted, small and free of runtime dependencies.

Goals: cookie lint for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Vary: Origin is needed when the allowed origin depends on the request, so the parser treats that case explicitly.
