# durec

durec grew out of a script I kept copying between projects to handle trace stats in log files.

durec: compact log utility for trace stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Usage

```sh
python -m durec input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Log rotation can split one event across two files.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
durec: line 1: fix - time zones are often implied rather than written
durec: line 2: warn - ANSI colour codes end up in files when a TTY is detected wro
durec: line 3: ok - multi-line stack traces break line-oriented tools
durec: line 4: fix - log rotation can split one event across two files
durec: line 5: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
durec: line 6: warn - timestamps come in several formats in the same file once ser
durec: line 7: ok - time zones are often implied rather than written
durec: line 8: warn - ANSI colour codes end up in files when a TTY is detected wro
durec: line 9: warn - multi-line stack traces break line-oriented tools
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

durec only handles trace stats for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
