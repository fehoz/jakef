# puqid design notes

These design notes explain why puqid keeps its table trace report sorted, small and free of runtime dependencies.

Goals: table trace for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases, so the parser treats that case explicitly.
