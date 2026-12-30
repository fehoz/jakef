# kawir

kawir grew out of a script I kept copying between projects to handle json count in log files.

kawir: compact log utility for json count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m kawir input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, log rotation can split one event across two files.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written.

## Example report

```
kawir: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
kawir: line 2: ok - log rotation can split one event across two files
kawir: line 3: ok - multi-line stack traces break line-oriented tools
kawir: line 4: ok - timestamps come in several formats in the same file once ser
kawir: line 5: warn - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
