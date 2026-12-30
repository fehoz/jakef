# nitok design notes

These design notes explain why nitok keeps its utf16 scan report sorted, small and free of runtime dependencies.

Scope: utf16 scan for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Deeply nested arrays can exhaust a recursive parser's stack, so the parser treats that case explicitly.
