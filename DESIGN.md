# raxuk design notes

These design notes explain why raxuk keeps its overlap trace report sorted, small and free of runtime dependencies.

Scope: overlap trace for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Some implementations accept seconds as a sixth field and others reject it, so the parser treats that case explicitly.
