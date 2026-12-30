# vikup

vikup is a small Python tool for pid audit on log files: it reads input, reports what it finds, and exits with a clear status code.

vikup: compact log utility for pid audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m vikup input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, multi-line stack traces break line-oriented tools.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written.

## Example report

```
vikup: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
vikup: line 2: fix - multi-line stack traces break line-oriented tools
vikup: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
vikup: line 4: ok - log rotation can split one event across two files
vikup: line 5: ok - timestamps come in several formats in the same file once ser
vikup: line 6: fix - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
