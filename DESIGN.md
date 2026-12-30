# vuhud design notes

These design notes explain why vuhud keeps its lock summary report sorted, small and free of runtime dependencies.

Scope: lock summary for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
