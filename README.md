# danec

danec checks log files for time stats problems and prints a short, stable report you can diff in CI.

danec: compact log utility for time stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, ANSI colour codes end up in files when a TTY is detected wrongly. Second, multi-line stack traces break line-oriented tools.

## Usage

```sh
python -m danec input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Time zones are often implied rather than written.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- Timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files.

## Example report

```
danec: line 1: fix - ANSI colour codes end up in files when a TTY is detected wro
danec: line 2: warn - multi-line stack traces break line-oriented tools
danec: line 3: fix - time zones are often implied rather than written
danec: line 4: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
danec: line 5: fix - timestamps come in several formats in the same file once ser
danec: line 6: warn - log rotation can split one event across two files
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

danec only handles time stats for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
