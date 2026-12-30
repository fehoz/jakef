# jujuz

This repository holds jujuz, a dependency-free Python helper that makes jsonl trace on log files predictable.

jujuz: compact log utility for jsonl trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m jujuz input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
jujuz: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
jujuz: line 2: fix - time zones are often implied rather than written
jujuz: line 3: ok - timestamps come in several formats in the same file once ser
jujuz: line 4: ok - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
