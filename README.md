# ropix

ropix grew out of a script I kept copying between projects to handle spf diff in network identifiers.

ropix: compact net utility for spf diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, private and reserved ranges change slowly but do change (RFC 6890 and successors). Second, IPv6 addresses have several valid textual forms for the same value.

## Usage

```sh
python -m ropix input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
ropix: record 1: ok - private and reserved ranges change slowly but do change (RFC
ropix: record 2: warn - IPv6 addresses have several valid textual forms for the same
ropix: record 3: fix - 4-byte ASNs can be written as plain integers or in asdot not
ropix: record 4: warn - CIDR blocks with host bits set are accepted by some tools an
ropix: record 5: ok - leading zeros in dotted IPv4 are octal to some libraries
ropix: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
ropix: record 7: ok - private and reserved ranges change slowly but do change (RFC
ropix: record 8: ok - IPv6 addresses have several valid textual forms for the same
ropix: record 9: fix - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
