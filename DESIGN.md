# zutid design notes

These design notes explain why zutid keeps its hex score report sorted, small and free of runtime dependencies.

Goals: hex score for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.
