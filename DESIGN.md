# fodoh design notes

These design notes explain why fodoh keeps its size map report sorted, small and free of runtime dependencies.

Goals: size map for JSON documents, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Integers above 2^53 lose precision when parsed as IEEE-754 doubles, so the parser treats that case explicitly.
