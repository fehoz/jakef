# ferel

ferel is a small Python tool for level scan on log files: it reads input, reports what it finds, and exits with a clear status code.

ferel: compact log utility for level scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because log rotation can split one event across two files. A related trap is that trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ferel input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Multi-line stack traces break line-oriented tools.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written.

## Example report

```
ferel: line 1: warn - log rotation can split one event across two files
ferel: line 2: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
ferel: line 3: ok - timestamps come in several formats in the same file once ser
ferel: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
ferel: line 5: fix - multi-line stack traces break line-oriented tools
ferel: line 6: fix - time zones are often implied rather than written
ferel: line 7: ok - log rotation can split one event across two files
ferel: line 8: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
