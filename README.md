# roqeb

roqeb grew out of a script I kept copying between projects to handle trace scan in log files.

roqeb: compact log utility for trace scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m roqeb input.log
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Time zones are often implied rather than written.

## Example report

```
roqeb: line 1: warn - multi-line stack traces break line-oriented tools
roqeb: line 2: fix - timestamps come in several formats in the same file once ser
roqeb: line 3: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
roqeb: line 4: warn - ANSI colour codes end up in files when a TTY is detected wro
roqeb: line 5: warn - log rotation can split one event across two files
roqeb: line 6: warn - time zones are often implied rather than written
roqeb: line 7: fix - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
