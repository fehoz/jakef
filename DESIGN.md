# tuzes design notes

These design notes explain why tuzes keeps its err scan report sorted, small and free of runtime dependencies.

Scope: err scan for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Timestamps come in several formats in the same file once services are mixed, so the parser treats that case explicitly.
