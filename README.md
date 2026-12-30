# jimah

This repository holds jimah, a dependency-free Python helper that makes dedup scan on log files predictable.

jimah: compact log utility for dedup scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m jimah input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Multi-line stack traces break line-oriented tools.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools.

## Example report

```
jimah: line 1: ok - time zones are often implied rather than written
jimah: line 2: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
jimah: line 3: fix - log rotation can split one event across two files
jimah: line 4: warn - timestamps come in several formats in the same file once ser
jimah: line 5: warn - ANSI colour codes end up in files when a TTY is detected wro
jimah: line 6: warn - multi-line stack traces break line-oriented tools
jimah: line 7: ok - time zones are often implied rather than written
jimah: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
jimah: line 9: ok - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
