# kadof

This repository holds kadof, a dependency-free Python helper that makes rotate fix on log files predictable.

kadof: compact log utility for rotate fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kadof input.log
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
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because log rotation can split one event across two files. A related trap is that timestamps come in several formats in the same file once services are mixed.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written.

## Example report

```
kadof: line 1: ok - log rotation can split one event across two files
kadof: line 2: ok - timestamps come in several formats in the same file once ser
kadof: line 3: warn - multi-line stack traces break line-oriented tools
kadof: line 4: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
kadof: line 5: ok - ANSI colour codes end up in files when a TTY is detected wro
kadof: line 6: fix - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

kadof only handles rotate fix for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
