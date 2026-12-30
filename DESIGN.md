# qobef design notes

These design notes explain why qobef keeps its missed scan report sorted, small and free of runtime dependencies.

Goals: missed scan for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, so the parser treats that case explicitly.
