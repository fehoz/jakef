# waqas

waqas grew out of a script I kept copying between projects to handle status count in log files.

waqas: compact log utility for status count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m waqas input.log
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
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: time zones are often implied rather than written, and timestamps come in several formats in the same file once services are mixed.

## Edge cases it handles

- Trace IDs may be hex, UUIDs or base64 depending on the tracer.
- ANSI colour codes end up in files when a TTY is detected wrongly.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones are often implied rather than written. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools.

## Example report

```
waqas: line 1: warn - time zones are often implied rather than written
waqas: line 2: fix - timestamps come in several formats in the same file once ser
waqas: line 3: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
waqas: line 4: fix - ANSI colour codes end up in files when a TTY is detected wro
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

waqas only handles status count for log files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
