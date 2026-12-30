# qejar

qejar grew out of a script I kept copying between projects to handle time count in log files.

qejar: compact log utility for time count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qejar input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N lines |

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
qejar: line 1: fix - time zones are often implied rather than written
qejar: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
qejar: line 3: ok - multi-line stack traces break line-oriented tools
qejar: line 4: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
qejar: line 5: fix - log rotation can split one event across two files
qejar: line 6: fix - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
