# huxit design notes

These design notes explain why huxit keeps its trigger guard report sorted, small and free of runtime dependencies.

Goals: trigger guard for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
