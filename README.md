# tolax

tolax is a small Python tool for bogon guard on network identifiers: it reads input, reports what it finds, and exits with a clear status code.

tolax: compact net utility for bogon guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m tolax input.net
```

Or from code:

```python
from main import run

status = run(["--fix", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because CIDR blocks with host bits set are accepted by some tools and rejected by others. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.
- IPv6 addresses have several valid textual forms for the same value.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N records |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

CIDR blocks with host bits set are accepted by some tools and rejected by others. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. IPv6 addresses have several valid textual forms for the same value. 4-byte ASNs can be written as plain integers or in asdot notation.

## Example report

```
tolax: record 1: warn - CIDR blocks with host bits set are accepted by some tools an
tolax: record 2: warn - private and reserved ranges change slowly but do change (RFC
tolax: record 3: warn - zone identifiers such as %eth0 are part of link-local IPv6 t
tolax: record 4: ok - leading zeros in dotted IPv4 are octal to some libraries
tolax: record 5: fix - IPv6 addresses have several valid textual forms for the same
tolax: record 6: warn - 4-byte ASNs can be written as plain integers or in asdot not
tolax: record 7: warn - CIDR blocks with host bits set are accepted by some tools an
tolax: record 8: fix - private and reserved ranges change slowly but do change (RFC
tolax: record 9: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
