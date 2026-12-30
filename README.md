# cenev

cenev grew out of a script I kept copying between projects to handle srv stats in network identifiers.

cenev: compact net utility for srv stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m cenev input.net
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Two details cause most bugs here. First, 4-byte ASNs can be written as plain integers or in asdot notation. Second, IPv6 addresses have several valid textual forms for the same value.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
cenev: record 1: fix - 4-byte ASNs can be written as plain integers or in asdot not
cenev: record 2: ok - IPv6 addresses have several valid textual forms for the same
cenev: record 3: fix - private and reserved ranges change slowly but do change (RFC
cenev: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
cenev: record 5: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
cenev: record 6: warn - leading zeros in dotted IPv4 are octal to some libraries
cenev: record 7: fix - 4-byte ASNs can be written as plain integers or in asdot not
cenev: record 8: ok - IPv6 addresses have several valid textual forms for the same
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
