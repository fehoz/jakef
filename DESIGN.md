# jocid design notes

These design notes explain why jocid keeps its sentence count report sorted, small and free of runtime dependencies.

Goals: sentence count for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A similarity ratio needs a stated denominator to be comparable, so the parser treats that case explicitly.
