# cicod

cicod grew out of a script I kept copying between projects to handle header sort in CSV files.

cicod: compact csv utility for header sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m cicod input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because header names often differ only in case, spaces or punctuation. A related trap is that RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Excel adds a BOM and may use semicolons in some locales.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
cicod: row 1: fix - header names often differ only in case, spaces or punctuatio
cicod: row 2: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
cicod: row 3: fix - mixed line endings appear when files are concatenated
cicod: row 4: fix - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
