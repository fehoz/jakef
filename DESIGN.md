# jedek design notes

These design notes explain why jedek keeps its url map report sorted, small and free of runtime dependencies.

Scope: url map for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
