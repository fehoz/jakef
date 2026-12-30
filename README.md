# toxes

toxes is a small Python tool for ipv4 diff on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

toxes: compact net utility for ipv4 diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m toxes input.net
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Leading zeros in dotted IPv4 are octal to some libraries.
- IPv6 addresses have several valid textual forms for the same value.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
toxes: record 1: warn - CIDR blocks with host bits set are accepted by some tools an
toxes: record 2: warn - private and reserved ranges change slowly but do change (RFC
toxes: record 3: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
toxes: record 4: warn - 4-byte ASNs can be written as plain integers or in asdot not
toxes: record 5: warn - leading zeros in dotted IPv4 are octal to some libraries
toxes: record 6: fix - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
