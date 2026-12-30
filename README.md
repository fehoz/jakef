# cafew

cafew is a small Python tool for mtu trace on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

cafew: compact net utility for mtu trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, leading zeros in dotted IPv4 are octal to some libraries. Second, private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Usage

```sh
python -m cafew input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
cafew: record 1: fix - leading zeros in dotted IPv4 are octal to some libraries
cafew: record 2: warn - private and reserved ranges change slowly but do change (RFC
cafew: record 3: ok - CIDR blocks with host bits set are accepted by some tools an
cafew: record 4: ok - IPv6 addresses have several valid textual forms for the same
cafew: record 5: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
cafew: record 6: fix - 4-byte ASNs can be written as plain integers or in asdot not
cafew: record 7: warn - leading zeros in dotted IPv4 are octal to some libraries
cafew: record 8: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
