# padij design notes

These design notes explain why padij keeps its quiet score report sorted, small and free of runtime dependencies.

Goals: quiet score for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
