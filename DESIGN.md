# cidix design notes

These design notes explain why cidix keeps its vacuum audit report sorted, small and free of runtime dependencies.

Scope: vacuum audit for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
