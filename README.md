# xajer

xajer is a small Python tool for ipv4 fix on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

xajer: compact net utility for ipv4 fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because 4-byte ASNs can be written as plain integers or in asdot notation. A related trap is that zone identifiers such as %eth0 are part of link-local IPv6 text.

## Usage

```sh
python -m xajer input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
xajer: record 1: fix - 4-byte ASNs can be written as plain integers or in asdot not
xajer: record 2: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
xajer: record 3: ok - IPv6 addresses have several valid textual forms for the same
xajer: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
xajer: record 5: fix - private and reserved ranges change slowly but do change (RFC
xajer: record 6: warn - leading zeros in dotted IPv4 are octal to some libraries
xajer: record 7: fix - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
