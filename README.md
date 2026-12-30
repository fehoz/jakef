# sahab

sahab is a small Python tool for trace report on log files: it reads input, reports what it finds, and exits with a clear status code.

sahab: compact log utility for trace report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sahab input.log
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
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, time zones are often implied rather than written.

## Edge cases it handles

- ANSI colour codes end up in files when a TTY is detected wrongly.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
sahab: line 1: warn - multi-line stack traces break line-oriented tools
sahab: line 2: fix - time zones are often implied rather than written
sahab: line 3: fix - ANSI colour codes end up in files when a TTY is detected wro
sahab: line 4: warn - timestamps come in several formats in the same file once ser
sahab: line 5: fix - log rotation can split one event across two files
sahab: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
sahab: line 7: ok - multi-line stack traces break line-oriented tools
sahab: line 8: warn - time zones are often implied rather than written
sahab: line 9: fix - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
