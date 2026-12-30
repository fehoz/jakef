# rotec design notes

These design notes explain why rotec keeps its flag guard report sorted, small and free of runtime dependencies.

Goals: flag guard for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
