# kijib design notes

These design notes explain why kijib keeps its hyphen report report sorted, small and free of runtime dependencies.

Goals: hyphen report for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons, so the parser treats that case explicitly.
