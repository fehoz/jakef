# wohez

This repository holds wohez, a dependency-free Python helper that makes ipv6 trace on network identifiers predictable.

wohez: compact net utility for ipv6 trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wohez input.net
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
| `--max N` | stop after N records |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because private and reserved ranges change slowly but do change (RFC 6890 and successors). A related trap is that CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
wohez: record 1: ok - private and reserved ranges change slowly but do change (RFC
wohez: record 2: fix - CIDR blocks with host bits set are accepted by some tools an
wohez: record 3: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
wohez: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
wohez: record 5: ok - leading zeros in dotted IPv4 are octal to some libraries
wohez: record 6: fix - IPv6 addresses have several valid textual forms for the same
wohez: record 7: fix - private and reserved ranges change slowly but do change (RFC
wohez: record 8: fix - CIDR blocks with host bits set are accepted by some tools an
wohez: record 9: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
