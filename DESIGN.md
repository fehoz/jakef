# relov design notes

These design notes explain why relov keeps its eol watch report sorted, small and free of runtime dependencies.

Goals: eol watch for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names often differ only in case, spaces or punctuation, so the parser treats that case explicitly.
