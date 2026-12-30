# wezoj design notes

These design notes explain why wezoj keeps its cors lint report sorted, small and free of runtime dependencies.

Goals: cors lint for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Vary: Origin is needed when the allowed origin depends on the request, so the parser treats that case explicitly.
