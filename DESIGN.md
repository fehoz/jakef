# hoxak design notes

These design notes explain why hoxak keeps its ipv4 lint report sorted, small and free of runtime dependencies.

Scope: ipv4 lint for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
