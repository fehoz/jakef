# lepun design notes

These design notes explain why lepun keeps its flag count report sorted, small and free of runtime dependencies.

Goals: flag count for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Variable expansion like ${VAR} is loader-specific, so the parser treats that case explicitly.
