# dezif design notes

These design notes explain why dezif keeps its ipv6 lint report sorted, small and free of runtime dependencies.

Goals: ipv6 lint for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
