# harex

This repository holds harex, a dependency-free Python helper that makes eol trace on CSV files predictable.

harex: compact csv utility for eol trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m harex input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: mixed line endings appear when files are concatenated, and empty trailing columns change the field count per row.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Excel adds a BOM and may use semicolons in some locales.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation.

## Example report

```
harex: row 1: ok - mixed line endings appear when files are concatenated
harex: row 2: fix - empty trailing columns change the field count per row
harex: row 3: ok - numeric-looking IDs lose leading zeros when opened in spread
harex: row 4: ok - Excel adds a BOM and may use semicolons in some locales
harex: row 5: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
harex: row 6: warn - header names often differ only in case, spaces or punctuatio
harex: row 7: ok - mixed line endings appear when files are concatenated
harex: row 8: ok - empty trailing columns change the field count per row
harex: row 9: warn - numeric-looking IDs lose leading zeros when opened in spread
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
