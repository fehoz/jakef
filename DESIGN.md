# huzil design notes

These design notes explain why huzil keeps its escape count report sorted, small and free of runtime dependencies.

Goals: escape count for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names often differ only in case, spaces or punctuation, so the parser treats that case explicitly.
