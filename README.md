# zeraq

zeraq is a small Python tool for subnet trace on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

zeraq: compact net utility for subnet trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m zeraq input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, 4-byte ASNs can be written as plain integers or in asdot notation. Second, leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- IPv6 addresses have several valid textual forms for the same value.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
zeraq: record 1: fix - 4-byte ASNs can be written as plain integers or in asdot not
zeraq: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
zeraq: record 3: fix - CIDR blocks with host bits set are accepted by some tools an
zeraq: record 4: warn - private and reserved ranges change slowly but do change (RFC
zeraq: record 5: ok - IPv6 addresses have several valid textual forms for the same
zeraq: record 6: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
zeraq: record 7: fix - 4-byte ASNs can be written as plain integers or in asdot not
zeraq: record 8: fix - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
