# ziful design notes

These design notes explain why ziful keeps its lease audit report sorted, small and free of runtime dependencies.

Goals: lease audit for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
