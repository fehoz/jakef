# kifuc

This repository holds kifuc, a dependency-free Python helper that makes trace audit on log files predictable.

kifuc: compact log utility for trace audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, ANSI colour codes end up in files when a TTY is detected wrongly. Second, trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Usage

```sh
python -m kifuc input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Multi-line stack traces break line-oriented tools.
- Time zones are often implied rather than written.
- Log rotation can split one event across two files.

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
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Multi-line stack traces break line-oriented tools. Time zones are often implied rather than written. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
kifuc: line 1: warn - ANSI colour codes end up in files when a TTY is detected wro
kifuc: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
kifuc: line 3: ok - multi-line stack traces break line-oriented tools
kifuc: line 4: ok - time zones are often implied rather than written
kifuc: line 5: warn - log rotation can split one event across two files
kifuc: line 6: ok - timestamps come in several formats in the same file once ser
kifuc: line 7: ok - ANSI colour codes end up in files when a TTY is detected wro
kifuc: line 8: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

kifuc only handles trace audit for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
