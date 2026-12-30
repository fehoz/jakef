# liwex design notes

These design notes explain why liwex keeps its collate stats report sorted, small and free of runtime dependencies.

Goals: collate stats for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A trailing semicolon is optional in some clients and required in others, so the parser treats that case explicitly.
