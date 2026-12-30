# lekaq design notes

These design notes explain why lekaq keeps its line audit report sorted, small and free of runtime dependencies.

Goals: line audit for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons, so the parser treats that case explicitly.
