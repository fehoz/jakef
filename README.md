# zebax

zebax grew out of a script I kept copying between projects to handle host scan in network identifiers.

zebax: compact net utility for host scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, CIDR blocks with host bits set are accepted by some tools and rejected by others. Second, leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zebax input.net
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Example report

```
zebax: record 1: fix - CIDR blocks with host bits set are accepted by some tools an
zebax: record 2: fix - leading zeros in dotted IPv4 are octal to some libraries
zebax: record 3: warn - 4-byte ASNs can be written as plain integers or in asdot not
zebax: record 4: warn - IPv6 addresses have several valid textual forms for the same
zebax: record 5: fix - private and reserved ranges change slowly but do change (RFC
zebax: record 6: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
zebax: record 7: warn - CIDR blocks with host bits set are accepted by some tools an
zebax: record 8: ok - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
