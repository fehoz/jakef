# sokah

sokah grew out of a script I kept copying between projects to handle field report in log files.

sokah: compact log utility for field report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sokah input.log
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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because ANSI colour codes end up in files when a TTY is detected wrongly. A related trap is that time zones are often implied rather than written.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files.

## Example report

```
sokah: line 1: warn - ANSI colour codes end up in files when a TTY is detected wro
sokah: line 2: warn - time zones are often implied rather than written
sokah: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
sokah: line 4: fix - timestamps come in several formats in the same file once ser
sokah: line 5: ok - multi-line stack traces break line-oriented tools
sokah: line 6: warn - log rotation can split one event across two files
sokah: line 7: warn - ANSI colour codes end up in files when a TTY is detected wro
sokah: line 8: ok - time zones are often implied rather than written
sokah: line 9: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
