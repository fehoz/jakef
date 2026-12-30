# bavus design notes

These design notes explain why bavus keeps its fts trace report sorted, small and free of runtime dependencies.

Scope: fts trace for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
