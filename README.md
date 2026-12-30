# tutug

tutug grew out of a script I kept copying between projects to handle asn count in network identifiers.

tutug: compact net utility for asn count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tutug input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, leading zeros in dotted IPv4 are octal to some libraries. Second, zone identifiers such as %eth0 are part of link-local IPv6 text.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
tutug: record 1: warn - leading zeros in dotted IPv4 are octal to some libraries
tutug: record 2: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
tutug: record 3: warn - IPv6 addresses have several valid textual forms for the same
tutug: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
tutug: record 5: warn - private and reserved ranges change slowly but do change (RFC
tutug: record 6: ok - CIDR blocks with host bits set are accepted by some tools an
tutug: record 7: ok - leading zeros in dotted IPv4 are octal to some libraries
tutug: record 8: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
tutug: record 9: ok - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
