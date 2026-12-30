# vexic design notes

These design notes explain why vexic keeps its bidi score report sorted, small and free of runtime dependencies.

Goals: bidi score for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Whitespace includes more than space and tab in Unicode, so the parser treats that case explicitly.
