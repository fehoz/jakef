# huxew

This repository holds huxew, a dependency-free Python helper that makes port lint on network identifiers predictable.

huxew: compact net utility for port lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m huxew input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that leading zeros in dotted IPv4 are octal to some libraries.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- IPv6 addresses have several valid textual forms for the same value.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Leading zeros in dotted IPv4 are octal to some libraries. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. 4-byte ASNs can be written as plain integers or in asdot notation. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
huxew: record 1: fix - CIDR blocks with host bits set are accepted by some tools an
huxew: record 2: fix - leading zeros in dotted IPv4 are octal to some libraries
huxew: record 3: ok - private and reserved ranges change slowly but do change (RFC
huxew: record 4: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
huxew: record 5: ok - 4-byte ASNs can be written as plain integers or in asdot not
huxew: record 6: warn - IPv6 addresses have several valid textual forms for the same
huxew: record 7: fix - CIDR blocks with host bits set are accepted by some tools an
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
