# wovor

wovor grew out of a script I kept copying between projects to handle json lint in log files.

wovor: compact log utility for json lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, log rotation can split one event across two files.

## Usage

```sh
python -m wovor input.log
```

Or from code:

```python
from main import run

status = run(["--fix", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Time zones are often implied rather than written.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Multi-line stack traces break line-oriented tools. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. ANSI colour codes end up in files when a TTY is detected wrongly. Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Example report

```
wovor: line 1: warn - multi-line stack traces break line-oriented tools
wovor: line 2: fix - log rotation can split one event across two files
wovor: line 3: ok - timestamps come in several formats in the same file once ser
wovor: line 4: ok - ANSI colour codes end up in files when a TTY is detected wro
wovor: line 5: warn - time zones are often implied rather than written
wovor: line 6: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

wovor only handles json lint for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
