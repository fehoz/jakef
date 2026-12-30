# supib

supib checks network identifiers for spf guard problems and prints a short, stable report you can diff in CI.

supib: compact net utility for spf guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m supib input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, zone identifiers such as %eth0 are part of link-local IPv6 text. Second, private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
supib: record 1: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
supib: record 2: ok - private and reserved ranges change slowly but do change (RFC
supib: record 3: fix - 4-byte ASNs can be written as plain integers or in asdot not
supib: record 4: warn - leading zeros in dotted IPv4 are octal to some libraries
supib: record 5: ok - IPv6 addresses have several valid textual forms for the same
supib: record 6: fix - CIDR blocks with host bits set are accepted by some tools an
supib: record 7: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
supib: record 8: ok - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
