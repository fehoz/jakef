# gurip design notes

These design notes explain why gurip keeps its ttl lint report sorted, small and free of runtime dependencies.

Scope: ttl lint for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- 4-byte ASNs can be written as plain integers or in asdot notation, so the parser treats that case explicitly.
