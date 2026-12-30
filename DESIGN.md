# vesig design notes

These design notes explain why vesig keeps its idx map report sorted, small and free of runtime dependencies.

Goals: idx map for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
