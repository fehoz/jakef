# ruxow design notes

These design notes explain why ruxow keeps its next stats report sorted, small and free of runtime dependencies.

Scope: next stats for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
