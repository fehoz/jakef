# baluc

This repository holds baluc, a dependency-free Python helper that makes host audit on network identifiers predictable.

baluc: compact net utility for host audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m baluc input.net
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: 4-byte ASNs can be written as plain integers or in asdot notation, and zone identifiers such as %eth0 are part of link-local IPv6 text.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
baluc: record 1: warn - 4-byte ASNs can be written as plain integers or in asdot not
baluc: record 2: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
baluc: record 3: ok - leading zeros in dotted IPv4 are octal to some libraries
baluc: record 4: warn - private and reserved ranges change slowly but do change (RFC
baluc: record 5: fix - IPv6 addresses have several valid textual forms for the same
baluc: record 6: ok - CIDR blocks with host bits set are accepted by some tools an
baluc: record 7: warn - 4-byte ASNs can be written as plain integers or in asdot not
baluc: record 8: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
