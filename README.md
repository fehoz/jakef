# faqod

faqod checks log files for err stats problems and prints a short, stable report you can diff in CI.

faqod: compact log utility for err stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m faqod input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.
- Log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Log rotation can split one event across two files.

## Example report

```
faqod: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
faqod: line 2: warn - multi-line stack traces break line-oriented tools
faqod: line 3: warn - ANSI colour codes end up in files when a TTY is detected wro
faqod: line 4: ok - timestamps come in several formats in the same file once ser
faqod: line 5: warn - time zones are often implied rather than written
faqod: line 6: ok - log rotation can split one event across two files
faqod: line 7: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
faqod: line 8: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

faqod only handles err stats for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
