# tibag design notes

These design notes explain why tibag keeps its burst watch report sorted, small and free of runtime dependencies.

Goals: burst watch for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Log rotation can split one event across two files, so the parser treats that case explicitly.
