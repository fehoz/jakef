# samum design notes

These design notes explain why samum keeps its pragma guard report sorted, small and free of runtime dependencies.

Scope: pragma guard for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
