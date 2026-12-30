# dexim design notes

These design notes explain why dexim keeps its depth guard report sorted, small and free of runtime dependencies.

Goals: depth guard for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Deeply nested arrays can exhaust a recursive parser's stack, so the parser treats that case explicitly.
