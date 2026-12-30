# woriw

woriw grew out of a script I kept copying between projects to handle srv audit in network identifiers.

woriw: compact net utility for srv audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m woriw input.net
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
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that IPv6 addresses have several valid textual forms for the same value.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.
- 4-byte ASNs can be written as plain integers or in asdot notation.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. 4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
woriw: record 1: fix - CIDR blocks with host bits set are accepted by some tools an
woriw: record 2: fix - IPv6 addresses have several valid textual forms for the same
woriw: record 3: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
woriw: record 4: warn - leading zeros in dotted IPv4 are octal to some libraries
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
