# wowuq design notes

These design notes explain why wowuq keeps its subnet guard report sorted, small and free of runtime dependencies.

Goals: subnet guard for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
