# satuk

This repository holds satuk, a dependency-free Python helper that makes dedup map on log files predictable.

satuk: compact log utility for dedup map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m satuk input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: ANSI colour codes end up in files when a TTY is detected wrongly, and time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
satuk: line 1: warn - ANSI colour codes end up in files when a TTY is detected wro
satuk: line 2: fix - time zones are often implied rather than written
satuk: line 3: ok - timestamps come in several formats in the same file once ser
satuk: line 4: ok - multi-line stack traces break line-oriented tools
satuk: line 5: warn - log rotation can split one event across two files
satuk: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
satuk: line 7: ok - ANSI colour codes end up in files when a TTY is detected wro
satuk: line 8: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
