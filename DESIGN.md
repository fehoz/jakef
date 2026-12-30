# wovor design notes

These design notes explain why wovor keeps its json lint report sorted, small and free of runtime dependencies.

Goals: json lint for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
