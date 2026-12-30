# pafer design notes

These design notes explain why pafer keeps its export guard report sorted, small and free of runtime dependencies.

Goals: export guard for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Variable expansion like ${VAR} is loader-specific, so the parser treats that case explicitly.
