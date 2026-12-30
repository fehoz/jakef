# wikev design notes

These design notes explain why wikev keeps its unused trace report sorted, small and free of runtime dependencies.

Goals: unused trace for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
