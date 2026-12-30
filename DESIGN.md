# cixud design notes

These design notes explain why cixud keeps its etag report report sorted, small and free of runtime dependencies.

Goals: etag report for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.
