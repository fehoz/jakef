# hovej

hovej checks log files for level audit problems and prints a short, stable report you can diff in CI.

hovej: compact log utility for level audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Usage

```sh
python -m hovej input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
hovej: line 1: warn - log rotation can split one event across two files
hovej: line 2: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
hovej: line 3: ok - time zones are often implied rather than written
hovej: line 4: warn - timestamps come in several formats in the same file once ser
hovej: line 5: ok - multi-line stack traces break line-oriented tools
hovej: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
hovej: line 7: warn - log rotation can split one event across two files
hovej: line 8: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
hovej: line 9: ok - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
