# tusix design notes

These design notes explain why tusix keeps its hex watch report sorted, small and free of runtime dependencies.

Goals: hex watch for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- SRI strings prefix the algorithm name, which plain digests lack, so the parser treats that case explicitly.
