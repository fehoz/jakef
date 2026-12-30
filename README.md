# basir

basir grew out of a script I kept copying between projects to handle ansi stats in log files.

basir: compact log utility for ansi stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m basir input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, ANSI colour codes end up in files when a TTY is detected wrongly. Second, multi-line stack traces break line-oriented tools.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- Time zones are often implied rather than written.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Time zones are often implied rather than written.

## Example report

```
basir: line 1: warn - ANSI colour codes end up in files when a TTY is detected wro
basir: line 2: fix - multi-line stack traces break line-oriented tools
basir: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
basir: line 4: ok - log rotation can split one event across two files
basir: line 5: warn - timestamps come in several formats in the same file once ser
basir: line 6: ok - time zones are often implied rather than written
basir: line 7: warn - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
