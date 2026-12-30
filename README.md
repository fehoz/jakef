# hoxak

This repository holds hoxak, a dependency-free Python helper that makes ipv4 lint on network identifiers predictable.

hoxak: compact net utility for ipv4 lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: leading zeros in dotted IPv4 are octal to some libraries, and CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m hoxak input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value.

## Example report

```
hoxak: record 1: ok - leading zeros in dotted IPv4 are octal to some libraries
hoxak: record 2: ok - CIDR blocks with host bits set are accepted by some tools an
hoxak: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
hoxak: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
hoxak: record 5: ok - private and reserved ranges change slowly but do change (RFC
hoxak: record 6: warn - IPv6 addresses have several valid textual forms for the same
hoxak: record 7: warn - leading zeros in dotted IPv4 are octal to some libraries
hoxak: record 8: ok - CIDR blocks with host bits set are accepted by some tools an
hoxak: record 9: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
