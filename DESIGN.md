# kiteb design notes

These design notes explain why kiteb keeps its array lint report sorted, small and free of runtime dependencies.

Scope: array lint for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Deeply nested arrays can exhaust a recursive parser's stack, so the parser treats that case explicitly.
