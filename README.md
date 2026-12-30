# kisub

kisub is a small Python tool for mac lint on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

kisub: compact net utility for mac lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kisub input.net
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
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Why

Two details cause most bugs here. First, CIDR blocks with host bits set are accepted by some tools and rejected by others. Second, leading zeros in dotted IPv4 are octal to some libraries.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
kisub: record 1: ok - CIDR blocks with host bits set are accepted by some tools an
kisub: record 2: warn - leading zeros in dotted IPv4 are octal to some libraries
kisub: record 3: warn - private and reserved ranges change slowly but do change (RFC
kisub: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
kisub: record 5: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
kisub: record 6: ok - IPv6 addresses have several valid textual forms for the same
kisub: record 7: warn - CIDR blocks with host bits set are accepted by some tools an
kisub: record 8: ok - leading zeros in dotted IPv4 are octal to some libraries
kisub: record 9: fix - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
