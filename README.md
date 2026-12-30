# febaz

This repository holds febaz, a dependency-free Python helper that makes ptr scan on network identifiers predictable.

febaz: compact net utility for ptr scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, 4-byte ASNs can be written as plain integers or in asdot notation. Second, zone identifiers such as %eth0 are part of link-local IPv6 text.

## Usage

```sh
python -m febaz input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Leading zeros in dotted IPv4 are octal to some libraries.
- IPv6 addresses have several valid textual forms for the same value.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N records |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed record; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Example report

```
febaz: record 1: ok - 4-byte ASNs can be written as plain integers or in asdot not
febaz: record 2: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
febaz: record 3: fix - leading zeros in dotted IPv4 are octal to some libraries
febaz: record 4: ok - IPv6 addresses have several valid textual forms for the same
febaz: record 5: fix - CIDR blocks with host bits set are accepted by some tools an
febaz: record 6: warn - private and reserved ranges change slowly but do change (RFC
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

febaz only handles ptr scan for network identifiers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
