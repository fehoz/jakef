# tibag

tibag grew out of a script I kept copying between projects to handle burst watch in log files.

tibag: compact log utility for burst watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tibag input.log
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones are often implied rather than written, and ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Log rotation can split one event across two files.

## Example report

```
tibag: line 1: ok - time zones are often implied rather than written
tibag: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
tibag: line 3: warn - timestamps come in several formats in the same file once ser
tibag: line 4: fix - multi-line stack traces break line-oriented tools
tibag: line 5: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
tibag: line 6: ok - log rotation can split one event across two files
tibag: line 7: warn - time zones are often implied rather than written
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
