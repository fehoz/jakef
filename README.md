# cirul

cirul checks log files for pid report problems and prints a short, stable report you can diff in CI.

cirul: compact log utility for pid report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and time zones are often implied rather than written.

## Usage

```sh
python -m cirul input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Log rotation can split one event across two files. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools.

## Example report

```
cirul: line 1: warn - log rotation can split one event across two files
cirul: line 2: fix - time zones are often implied rather than written
cirul: line 3: fix - timestamps come in several formats in the same file once ser
cirul: line 4: fix - ANSI colour codes end up in files when a TTY is detected wro
cirul: line 5: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
cirul: line 6: warn - multi-line stack traces break line-oriented tools
cirul: line 7: fix - log rotation can split one event across two files
cirul: line 8: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
