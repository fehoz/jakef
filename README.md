# kadid

kadid is a small Python tool for latency map on log files: it reads input, reports what it finds, and exits with a clear status code.

kadid: compact log utility for latency map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kadid input.log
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools.

## Example report

```
kadid: line 1: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
kadid: line 2: fix - time zones are often implied rather than written
kadid: line 3: fix - log rotation can split one event across two files
kadid: line 4: ok - timestamps come in several formats in the same file once ser
kadid: line 5: fix - ANSI colour codes end up in files when a TTY is detected wro
kadid: line 6: fix - multi-line stack traces break line-oriented tools
kadid: line 7: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
