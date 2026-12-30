# tefap design notes

These design notes explain why tefap keeps its pragma count report sorted, small and free of runtime dependencies.

Goals: pragma count for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
