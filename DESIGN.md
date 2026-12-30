# qagip design notes

These design notes explain why qagip keeps its port stats report sorted, small and free of runtime dependencies.

Goals: port stats for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
