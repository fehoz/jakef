# fajeq

This repository holds fajeq, a dependency-free Python helper that makes slow report on log files predictable.

fajeq: compact log utility for slow report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, timestamps come in several formats in the same file once services are mixed. Second, time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fajeq input.log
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files.

## Example report

```
fajeq: line 1: warn - timestamps come in several formats in the same file once ser
fajeq: line 2: warn - time zones are often implied rather than written
fajeq: line 3: warn - multi-line stack traces break line-oriented tools
fajeq: line 4: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
fajeq: line 5: warn - ANSI colour codes end up in files when a TTY is detected wro
fajeq: line 6: fix - log rotation can split one event across two files
fajeq: line 7: warn - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
