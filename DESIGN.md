# muniz design notes

These design notes explain why muniz keeps its zero map report sorted, small and free of runtime dependencies.

Scope: zero map for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Whitespace includes more than space and tab in Unicode, so the parser treats that case explicitly.
