# gisof

This repository holds gisof, a dependency-free Python helper that makes ipv4 audit on network identifiers predictable.

gisof: compact net utility for ipv4 audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, CIDR blocks with host bits set are accepted by some tools and rejected by others. Second, IPv6 addresses have several valid textual forms for the same value.

## Usage

```sh
python -m gisof input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
gisof: record 1: fix - CIDR blocks with host bits set are accepted by some tools an
gisof: record 2: warn - IPv6 addresses have several valid textual forms for the same
gisof: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
gisof: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
gisof: record 5: ok - private and reserved ranges change slowly but do change (RFC
gisof: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
gisof: record 7: ok - CIDR blocks with host bits set are accepted by some tools an
gisof: record 8: ok - IPv6 addresses have several valid textual forms for the same
gisof: record 9: warn - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
