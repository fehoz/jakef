# wirod design notes

These design notes explain why wirod keeps its pragma fix report sorted, small and free of runtime dependencies.

Scope: pragma fix for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
