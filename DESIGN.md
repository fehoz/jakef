# zukus design notes

These design notes explain why zukus keeps its trigger stats report sorted, small and free of runtime dependencies.

Scope: trigger stats for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
