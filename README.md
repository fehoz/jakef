# jeneq

jeneq checks network identifiers for port audit problems and prints a short, stable report you can diff in CI.

jeneq: compact net utility for port audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because leading zeros in dotted IPv4 are octal to some libraries. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Usage

```sh
python -m jeneq input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- 4-byte ASNs can be written as plain integers or in asdot notation.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). 4-byte ASNs can be written as plain integers or in asdot notation. CIDR blocks with host bits set are accepted by some tools and rejected by others. Zone identifiers such as %eth0 are part of link-local IPv6 text. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
jeneq: record 1: warn - leading zeros in dotted IPv4 are octal to some libraries
jeneq: record 2: warn - private and reserved ranges change slowly but do change (RFC
jeneq: record 3: warn - 4-byte ASNs can be written as plain integers or in asdot not
jeneq: record 4: fix - CIDR blocks with host bits set are accepted by some tools an
jeneq: record 5: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
jeneq: record 6: ok - IPv6 addresses have several valid textual forms for the same
jeneq: record 7: warn - leading zeros in dotted IPv4 are octal to some libraries
jeneq: record 8: fix - private and reserved ranges change slowly but do change (RFC
jeneq: record 9: warn - 4-byte ASNs can be written as plain integers or in asdot not
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
