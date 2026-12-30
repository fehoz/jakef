# huses

This repository holds huses, a dependency-free Python helper that makes ttl count on network identifiers predictable.

huses: compact net utility for ttl count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, IPv6 addresses have several valid textual forms for the same value. Second, CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m huses input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N records |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
huses: record 1: fix - IPv6 addresses have several valid textual forms for the same
huses: record 2: ok - CIDR blocks with host bits set are accepted by some tools an
huses: record 3: warn - leading zeros in dotted IPv4 are octal to some libraries
huses: record 4: warn - private and reserved ranges change slowly but do change (RFC
huses: record 5: ok - 4-byte ASNs can be written as plain integers or in asdot not
huses: record 6: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
huses: record 7: fix - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
