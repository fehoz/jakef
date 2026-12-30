# lazit

lazit grew out of a script I kept copying between projects to handle dedup lint in log files.

lazit: compact log utility for dedup lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, trace IDs may be hex, UUIDs or base64 depending on the tracer. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Usage

```sh
python -m lazit input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed line; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Timestamps come in several formats in the same file once services are mixed. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Log rotation can split one event across two files.

## Example report

```
lazit: line 1: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
lazit: line 2: ok - ANSI colour codes end up in files when a TTY is detected wro
lazit: line 3: fix - timestamps come in several formats in the same file once ser
lazit: line 4: warn - multi-line stack traces break line-oriented tools
lazit: line 5: ok - time zones are often implied rather than written
lazit: line 6: fix - log rotation can split one event across two files
lazit: line 7: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
lazit: line 8: ok - ANSI colour codes end up in files when a TTY is detected wro
lazit: line 9: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

lazit only handles dedup lint for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
