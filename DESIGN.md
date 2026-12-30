# cozaj design notes

These design notes explain why cozaj keeps its page audit report sorted, small and free of runtime dependencies.

Scope: page audit for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
