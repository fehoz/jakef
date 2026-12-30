# kofip design notes

These design notes explain why kofip keeps its vacuum stats report sorted, small and free of runtime dependencies.

Goals: vacuum stats for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
