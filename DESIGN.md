# jipod design notes

These design notes explain why jipod keeps its dedup report report sorted, small and free of runtime dependencies.

Scope: dedup report for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- ANSI colour codes end up in files when a TTY is detected wrongly, so the parser treats that case explicitly.
