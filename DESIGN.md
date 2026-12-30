# vonub design notes

These design notes explain why vonub keeps its slow trace report sorted, small and free of runtime dependencies.

Goals: slow trace for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- ANSI colour codes end up in files when a TTY is detected wrongly, so the parser treats that case explicitly.
