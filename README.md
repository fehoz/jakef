# jiwif

jiwif grew out of a script I kept copying between projects to handle host summary in network identifiers.

jiwif: compact net utility for host summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, private and reserved ranges change slowly but do change (RFC 6890 and successors). Second, CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Usage

```sh
python -m jiwif input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- IPv6 addresses have several valid textual forms for the same value.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Private and reserved ranges change slowly but do change (RFC 6890 and successors). CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries.

## Example report

```
jiwif: record 1: warn - private and reserved ranges change slowly but do change (RFC
jiwif: record 2: warn - CIDR blocks with host bits set are accepted by some tools an
jiwif: record 3: ok - IPv6 addresses have several valid textual forms for the same
jiwif: record 4: ok - 4-byte ASNs can be written as plain integers or in asdot not
jiwif: record 5: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
jiwif: record 6: ok - leading zeros in dotted IPv4 are octal to some libraries
jiwif: record 7: warn - private and reserved ranges change slowly but do change (RFC
jiwif: record 8: fix - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
