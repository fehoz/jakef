# qufur

qufur grew out of a script I kept copying between projects to handle jsonl summary in log files.

qufur: compact log utility for jsonl summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m qufur input.log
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
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: log rotation can split one event across two files, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Time zones are often implied rather than written.
- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Log rotation can split one event across two files. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
qufur: line 1: fix - log rotation can split one event across two files
qufur: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
qufur: line 3: ok - time zones are often implied rather than written
qufur: line 4: fix - multi-line stack traces break line-oriented tools
qufur: line 5: ok - timestamps come in several formats in the same file once ser
qufur: line 6: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
