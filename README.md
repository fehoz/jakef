# gurip

gurip is a small Python tool for ttl lint on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

gurip: compact net utility for ttl lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: leading zeros in dotted IPv4 are octal to some libraries, and zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gurip input.net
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
gurip: record 1: warn - leading zeros in dotted IPv4 are octal to some libraries
gurip: record 2: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
gurip: record 3: ok - private and reserved ranges change slowly but do change (RFC
gurip: record 4: warn - CIDR blocks with host bits set are accepted by some tools an
gurip: record 5: ok - IPv6 addresses have several valid textual forms for the same
gurip: record 6: warn - 4-byte ASNs can be written as plain integers or in asdot not
gurip: record 7: warn - leading zeros in dotted IPv4 are octal to some libraries
gurip: record 8: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
gurip: record 9: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
