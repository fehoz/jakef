# zutit design notes

These design notes explain why zutit keeps its wal stats report sorted, small and free of runtime dependencies.

Scope: wal stats for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
