# recum design notes

These design notes explain why recum keeps its backoff report report sorted, small and free of runtime dependencies.

Scope: backoff report for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- @reboot and other macros are not portable across schedulers, so the parser treats that case explicitly.
