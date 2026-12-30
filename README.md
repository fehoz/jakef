# joxup

joxup checks log files for level summary problems and prints a short, stable report you can diff in CI.

joxup: compact log utility for level summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m joxup input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line stack traces break line-oriented tools, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Time zones are often implied rather than written.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
joxup: line 1: fix - multi-line stack traces break line-oriented tools
joxup: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
joxup: line 3: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
joxup: line 4: fix - time zones are often implied rather than written
joxup: line 5: fix - log rotation can split one event across two files
joxup: line 6: fix - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
