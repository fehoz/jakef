# duhub

This repository holds duhub, a dependency-free Python helper that makes ansi count on log files predictable.

duhub: compact log utility for ansi count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: multi-line stack traces break line-oriented tools, and time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m duhub input.log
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
duhub: line 1: fix - multi-line stack traces break line-oriented tools
duhub: line 2: ok - time zones are often implied rather than written
duhub: line 3: ok - ANSI colour codes end up in files when a TTY is detected wro
duhub: line 4: ok - log rotation can split one event across two files
duhub: line 5: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
