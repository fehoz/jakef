# sehul design notes

These design notes explain why sehul keeps its seq sort report sorted, small and free of runtime dependencies.

Scope: seq sort for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
