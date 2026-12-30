# velih design notes

These design notes explain why velih keeps its salt guard report sorted, small and free of runtime dependencies.

Goals: salt guard for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- The same file hashed in text mode on Windows can differ, so the parser treats that case explicitly.
