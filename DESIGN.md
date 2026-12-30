# mujef design notes

These design notes explain why mujef keeps its digest score report sorted, small and free of runtime dependencies.

Goals: digest score for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Line-ending conversion changes the hash of a text file, so the parser treats that case explicitly.
