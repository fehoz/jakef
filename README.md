# cibac

cibac checks log files for burst count problems and prints a short, stable report you can diff in CI.

cibac: compact log utility for burst count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, log rotation can split one event across two files. Second, multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m cibac input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
cibac: line 1: ok - log rotation can split one event across two files
cibac: line 2: warn - multi-line stack traces break line-oriented tools
cibac: line 3: fix - timestamps come in several formats in the same file once ser
cibac: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
cibac: line 5: fix - time zones are often implied rather than written
cibac: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
cibac: line 7: fix - log rotation can split one event across two files
cibac: line 8: warn - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
