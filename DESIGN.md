# zigar design notes

These design notes explain why zigar keeps its bool report report sorted, small and free of runtime dependencies.

Scope: bool report for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
