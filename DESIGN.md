# zozuv design notes

These design notes explain why zozuv keeps its schema audit report sorted, small and free of runtime dependencies.

Goals: schema audit for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
