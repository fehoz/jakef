# fumoj design notes

These design notes explain why fumoj keeps its grapheme map report sorted, small and free of runtime dependencies.

Goals: grapheme map for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- The longest common subsequence is quadratic in time without pruning, so the parser treats that case explicitly.
