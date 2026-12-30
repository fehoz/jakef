# fiwiv design notes

These design notes explain why fiwiv keeps its indent lint report sorted, small and free of runtime dependencies.

Goals: indent lint for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Whitespace includes more than space and tab in Unicode, so the parser treats that case explicitly.
