# rudul design notes

These design notes explain why rudul keeps its b64url score report sorted, small and free of runtime dependencies.

Scope: b64url score for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Hex digests may be upper or lower case for the same value, so the parser treats that case explicitly.
