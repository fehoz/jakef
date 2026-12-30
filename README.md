# zahan

zahan is a small Python tool for field trace on log files: it reads input, reports what it finds, and exits with a clear status code.

zahan: compact log utility for field trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zahan input.log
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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because multi-line stack traces break line-oriented tools. A related trap is that log rotation can split one event across two files.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
zahan: line 1: ok - multi-line stack traces break line-oriented tools
zahan: line 2: ok - log rotation can split one event across two files
zahan: line 3: warn - ANSI colour codes end up in files when a TTY is detected wro
zahan: line 4: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
zahan: line 5: warn - time zones are often implied rather than written
zahan: line 6: fix - timestamps come in several formats in the same file once ser
zahan: line 7: fix - multi-line stack traces break line-oriented tools
zahan: line 8: warn - log rotation can split one event across two files
zahan: line 9: warn - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
