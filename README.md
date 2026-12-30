# vuqul

This repository holds vuqul, a dependency-free Python helper that makes sci stats on CSV files predictable.

vuqul: compact csv utility for sci stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m vuqul input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
vuqul: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
vuqul: row 2: warn - numeric-looking IDs lose leading zeros when opened in spread
vuqul: row 3: warn - header names often differ only in case, spaces or punctuatio
vuqul: row 4: warn - empty trailing columns change the field count per row
vuqul: row 5: fix - mixed line endings appear when files are concatenated
vuqul: row 6: ok - Excel adds a BOM and may use semicolons in some locales
vuqul: row 7: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
vuqul: row 8: ok - numeric-looking IDs lose leading zeros when opened in spread
vuqul: row 9: fix - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
