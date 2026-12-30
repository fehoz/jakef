# qosav design notes

These design notes explain why qosav keeps its lease stats report sorted, small and free of runtime dependencies.

Scope: lease stats for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
