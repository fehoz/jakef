# xabes

xabes checks network identifiers for srv watch problems and prints a short, stable report you can diff in CI.

xabes: compact net utility for srv watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xabes input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because 4-byte ASNs can be written as plain integers or in asdot notation. A related trap is that private and reserved ranges change slowly but do change (RFC 6890 and successors).

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- Leading zeros in dotted IPv4 are octal to some libraries.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.

## FAQ

**Does it change my network identifiers?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

4-byte ASNs can be written as plain integers or in asdot notation. Private and reserved ranges change slowly but do change (RFC 6890 and successors). Zone identifiers such as %eth0 are part of link-local IPv6 text. Leading zeros in dotted IPv4 are octal to some libraries. CIDR blocks with host bits set are accepted by some tools and rejected by others. IPv6 addresses have several valid textual forms for the same value.

## Example report

```
xabes: record 1: fix - 4-byte ASNs can be written as plain integers or in asdot not
xabes: record 2: warn - private and reserved ranges change slowly but do change (RFC
xabes: record 3: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
xabes: record 4: ok - leading zeros in dotted IPv4 are octal to some libraries
xabes: record 5: fix - CIDR blocks with host bits set are accepted by some tools an
xabes: record 6: fix - IPv6 addresses have several valid textual forms for the same
xabes: record 7: ok - 4-byte ASNs can be written as plain integers or in asdot not
xabes: record 8: fix - private and reserved ranges change slowly but do change (RFC
xabes: record 9: fix - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
