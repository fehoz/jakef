# saheg design notes

These design notes explain why saheg keeps its burst score report sorted, small and free of runtime dependencies.

Goals: burst score for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Log rotation can split one event across two files, so the parser treats that case explicitly.
