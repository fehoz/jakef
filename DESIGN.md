# judet design notes

These design notes explain why judet keeps its explain guard report sorted, small and free of runtime dependencies.

Scope: explain guard for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
