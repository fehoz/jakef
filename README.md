# lemoz

lemoz checks CSV files for type fix problems and prints a short, stable report you can diff in CI.

lemoz: compact csv utility for type fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m lemoz input.csv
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.

## FAQ

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row.

## Example report

```
lemoz: row 1: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
lemoz: row 2: fix - numeric-looking IDs lose leading zeros when opened in spread
lemoz: row 3: fix - mixed line endings appear when files are concatenated
lemoz: row 4: warn - header names often differ only in case, spaces or punctuatio
lemoz: row 5: warn - Excel adds a BOM and may use semicolons in some locales
lemoz: row 6: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
