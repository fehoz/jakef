# pelur design notes

These design notes explain why pelur keeps its vacuum lint report sorted, small and free of runtime dependencies.

Scope: vacuum lint for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
