# demov

demov checks log files for time lint problems and prints a short, stable report you can diff in CI.

demov: compact log utility for time lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because ANSI colour codes end up in files when a TTY is detected wrongly. A related trap is that trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Usage

```sh
python -m demov input.log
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
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.
- Timestamps come in several formats in the same file once services are mixed.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N lines |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

ANSI colour codes end up in files when a TTY is detected wrongly. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. Timestamps come in several formats in the same file once services are mixed.

## Example report

```
demov: line 1: fix - ANSI colour codes end up in files when a TTY is detected wro
demov: line 2: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
demov: line 3: ok - time zones are often implied rather than written
demov: line 4: ok - log rotation can split one event across two files
demov: line 5: warn - multi-line stack traces break line-oriented tools
demov: line 6: warn - timestamps come in several formats in the same file once ser
demov: line 7: warn - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

demov only handles time lint for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
