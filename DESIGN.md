# fuhew design notes

These design notes explain why fuhew keeps its cron audit report sorted, small and free of runtime dependencies.

Goals: cron audit for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed, so the parser treats that case explicitly.
