# herap design notes

These design notes explain why herap keeps its line lint report sorted, small and free of runtime dependencies.

Goals: line lint for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Grapheme clusters, not code points, are what users see as characters, so the parser treats that case explicitly.
