# moweg design notes

These design notes explain why moweg keeps its bidi sort report sorted, small and free of runtime dependencies.

Goals: bidi sort for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A similarity ratio needs a stated denominator to be comparable, so the parser treats that case explicitly.
