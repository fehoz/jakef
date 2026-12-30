# dunoc

dunoc is a small Python tool for level sort on log files: it reads input, reports what it finds, and exits with a clear status code.

dunoc: compact log utility for level sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because time zones are often implied rather than written. A related trap is that ANSI colour codes end up in files when a TTY is detected wrongly.

## Usage

```sh
python -m dunoc input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files.

## Example report

```
dunoc: line 1: fix - time zones are often implied rather than written
dunoc: line 2: fix - ANSI colour codes end up in files when a TTY is detected wro
dunoc: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
dunoc: line 4: fix - timestamps come in several formats in the same file once ser
dunoc: line 5: warn - multi-line stack traces break line-oriented tools
dunoc: line 6: fix - log rotation can split one event across two files
dunoc: line 7: fix - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

dunoc only handles level sort for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
