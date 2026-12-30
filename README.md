# wubad

wubad is a small Python tool for rotate count on log files: it reads input, reports what it finds, and exits with a clear status code.

wubad: compact log utility for rotate count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because timestamps come in several formats in the same file once services are mixed. A related trap is that time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wubad input.log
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
wubad: line 1: fix - timestamps come in several formats in the same file once ser
wubad: line 2: warn - time zones are often implied rather than written
wubad: line 3: ok - ANSI colour codes end up in files when a TTY is detected wro
wubad: line 4: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
wubad: line 5: fix - log rotation can split one event across two files
wubad: line 6: ok - multi-line stack traces break line-oriented tools
wubad: line 7: fix - timestamps come in several formats in the same file once ser
wubad: line 8: ok - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
