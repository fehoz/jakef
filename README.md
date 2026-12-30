# bilaw

bilaw is a small Python tool for srv trace on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

bilaw: compact net utility for srv trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bilaw input.net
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
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because 4-byte ASNs can be written as plain integers or in asdot notation. A related trap is that zone identifiers such as %eth0 are part of link-local IPv6 text.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Leading zeros in dotted IPv4 are octal to some libraries.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Example report

```
bilaw: record 1: fix - 4-byte ASNs can be written as plain integers or in asdot not
bilaw: record 2: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
bilaw: record 3: warn - IPv6 addresses have several valid textual forms for the same
bilaw: record 4: warn - private and reserved ranges change slowly but do change (RFC
bilaw: record 5: warn - leading zeros in dotted IPv4 are octal to some libraries
bilaw: record 6: ok - CIDR blocks with host bits set are accepted by some tools an
bilaw: record 7: ok - 4-byte ASNs can be written as plain integers or in asdot not
bilaw: record 8: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
bilaw: record 9: warn - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
