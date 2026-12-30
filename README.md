# movob

movob checks network identifiers for dhcp report problems and prints a short, stable report you can diff in CI.

movob: compact net utility for dhcp report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, IPv6 addresses have several valid textual forms for the same value. Second, 4-byte ASNs can be written as plain integers or in asdot notation.

## Usage

```sh
python -m movob input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
movob: record 1: ok - IPv6 addresses have several valid textual forms for the same
movob: record 2: ok - 4-byte ASNs can be written as plain integers or in asdot not
movob: record 3: warn - private and reserved ranges change slowly but do change (RFC
movob: record 4: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
movob: record 5: warn - CIDR blocks with host bits set are accepted by some tools an
movob: record 6: warn - leading zeros in dotted IPv4 are octal to some libraries
movob: record 7: fix - IPv6 addresses have several valid textual forms for the same
movob: record 8: ok - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
