# qixak design notes

These design notes explain why qixak keeps its cadence watch report sorted, small and free of runtime dependencies.

Scope: cadence watch for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Some implementations accept seconds as a sixth field and others reject it, so the parser treats that case explicitly.
