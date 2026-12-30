# zupuk

This repository holds zupuk, a dependency-free Python helper that makes spf stats on network identifiers predictable.

zupuk: compact net utility for spf stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zupuk input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that IPv6 addresses have several valid textual forms for the same value.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Leading zeros in dotted IPv4 are octal to some libraries.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
zupuk: record 1: ok - CIDR blocks with host bits set are accepted by some tools an
zupuk: record 2: ok - IPv6 addresses have several valid textual forms for the same
zupuk: record 3: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
zupuk: record 4: fix - 4-byte ASNs can be written as plain integers or in asdot not
zupuk: record 5: warn - private and reserved ranges change slowly but do change (RFC
zupuk: record 6: fix - leading zeros in dotted IPv4 are octal to some libraries
zupuk: record 7: fix - CIDR blocks with host bits set are accepted by some tools an
zupuk: record 8: warn - IPv6 addresses have several valid textual forms for the same
zupuk: record 9: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
