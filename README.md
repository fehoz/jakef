# tugul

This repository holds tugul, a dependency-free Python helper that makes ptr stats on network identifiers predictable.

tugul: compact net utility for ptr stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tugul input.net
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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: CIDR blocks with host bits set are accepted by some tools and rejected by others, and leading zeros in dotted IPv4 are octal to some libraries.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
tugul: record 1: warn - CIDR blocks with host bits set are accepted by some tools an
tugul: record 2: fix - leading zeros in dotted IPv4 are octal to some libraries
tugul: record 3: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
tugul: record 4: fix - private and reserved ranges change slowly but do change (RFC
tugul: record 5: warn - 4-byte ASNs can be written as plain integers or in asdot not
tugul: record 6: fix - IPv6 addresses have several valid textual forms for the same
tugul: record 7: ok - CIDR blocks with host bits set are accepted by some tools an
tugul: record 8: ok - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
