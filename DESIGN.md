# norok design notes

These design notes explain why norok keeps its field guard report sorted, small and free of runtime dependencies.

Goals: field guard for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
