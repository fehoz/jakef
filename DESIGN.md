# jujuz design notes

These design notes explain why jujuz keeps its jsonl trace report sorted, small and free of runtime dependencies.

Goals: jsonl trace for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- ANSI colour codes end up in files when a TTY is detected wrongly, so the parser treats that case explicitly.
