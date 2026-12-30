# kival

kival is a small Python tool for ansi score on log files: it reads input, reports what it finds, and exits with a clear status code.

kival: compact log utility for ansi score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m kival input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
kival: line 1: fix - timestamps come in several formats in the same file once ser
kival: line 2: warn - log rotation can split one event across two files
kival: line 3: fix - multi-line stack traces break line-oriented tools
kival: line 4: fix - time zones are often implied rather than written
kival: line 5: ok - ANSI colour codes end up in files when a TTY is detected wro
kival: line 6: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
kival: line 7: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
