# giqax

This repository holds giqax, a dependency-free Python helper that makes latency stats on log files predictable.

giqax: compact log utility for latency stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: trace IDs may be hex, UUIDs or base64 depending on the tracer, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Usage

```sh
python -m giqax input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones are often implied rather than written.
- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files.

## Example report

```
giqax: line 1: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
giqax: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
giqax: line 3: fix - time zones are often implied rather than written
giqax: line 4: fix - timestamps come in several formats in the same file once ser
giqax: line 5: ok - multi-line stack traces break line-oriented tools
giqax: line 6: ok - log rotation can split one event across two files
giqax: line 7: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
giqax: line 8: fix - ANSI colour codes end up in files when a TTY is detected wro
giqax: line 9: ok - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
