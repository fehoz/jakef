# rizek

This repository holds rizek, a dependency-free Python helper that makes trace score on log files predictable.

rizek: compact log utility for trace score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, ANSI colour codes end up in files when a TTY is detected wrongly. Second, multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m rizek input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Log rotation can split one event across two files.
- Time zones are often implied rather than written.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
rizek: line 1: fix - ANSI colour codes end up in files when a TTY is detected wro
rizek: line 2: warn - multi-line stack traces break line-oriented tools
rizek: line 3: ok - log rotation can split one event across two files
rizek: line 4: fix - time zones are often implied rather than written
rizek: line 5: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
rizek: line 6: fix - timestamps come in several formats in the same file once ser
rizek: line 7: ok - ANSI colour codes end up in files when a TTY is detected wro
rizek: line 8: ok - multi-line stack traces break line-oriented tools
rizek: line 9: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
