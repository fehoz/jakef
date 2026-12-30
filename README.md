# lezez

lezez grew out of a script I kept copying between projects to handle srv report in network identifiers.

lezez: compact net utility for srv report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lezez input.net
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |

## Why

Two details cause most bugs here. First, private and reserved ranges change slowly but do change (RFC 6890 and successors). Second, IPv6 addresses have several valid textual forms for the same value.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
lezez: record 1: fix - private and reserved ranges change slowly but do change (RFC
lezez: record 2: ok - IPv6 addresses have several valid textual forms for the same
lezez: record 3: ok - leading zeros in dotted IPv4 are octal to some libraries
lezez: record 4: fix - 4-byte ASNs can be written as plain integers or in asdot not
lezez: record 5: ok - CIDR blocks with host bits set are accepted by some tools an
lezez: record 6: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
lezez: record 7: fix - private and reserved ranges change slowly but do change (RFC
lezez: record 8: fix - IPv6 addresses have several valid textual forms for the same
lezez: record 9: ok - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
