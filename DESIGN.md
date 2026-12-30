# hodem design notes

These design notes explain why hodem keeps its xxhash summary report sorted, small and free of runtime dependencies.

Scope: xxhash summary for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- The same file hashed in text mode on Windows can differ, so the parser treats that case explicitly.
