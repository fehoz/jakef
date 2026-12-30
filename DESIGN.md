# xukip design notes

These design notes explain why xukip keeps its asn summary report sorted, small and free of runtime dependencies.

Goals: asn summary for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- 4-byte ASNs can be written as plain integers or in asdot notation, so the parser treats that case explicitly.
