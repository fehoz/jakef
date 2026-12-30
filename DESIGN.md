# larol design notes

These design notes explain why larol keeps its cron diff report sorted, small and free of runtime dependencies.

Goals: cron diff for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.
