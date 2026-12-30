# jexon design notes

These design notes explain why jexon keeps its utf8 report report sorted, small and free of runtime dependencies.

Scope: utf8 report for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names often differ only in case, spaces or punctuation, so the parser treats that case explicitly.
