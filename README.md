# tedam

tedam grew out of a script I kept copying between projects to handle dedup guard in log files.

tedam: compact log utility for dedup guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tedam input.log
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Time zones are often implied rather than written.

## FAQ

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Time zones are often implied rather than written.

## Example report

```
tedam: line 1: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
tedam: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
tedam: line 3: fix - multi-line stack traces break line-oriented tools
tedam: line 4: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
