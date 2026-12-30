# fiqis design notes

These design notes explain why fiqis keeps its mac stats report sorted, small and free of runtime dependencies.

Goals: mac stats for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
