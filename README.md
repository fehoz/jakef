# bexud

bexud checks CSV files for type diff problems and prints a short, stable report you can diff in CI.

bexud: compact csv utility for type diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that mixed line endings appear when files are concatenated.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m bexud input.csv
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Excel adds a BOM and may use semicolons in some locales.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row.

## Example report

```
bexud: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
bexud: row 2: ok - mixed line endings appear when files are concatenated
bexud: row 3: fix - header names often differ only in case, spaces or punctuatio
bexud: row 4: warn - Excel adds a BOM and may use semicolons in some locales
bexud: row 5: warn - numeric-looking IDs lose leading zeros when opened in spread
bexud: row 6: warn - empty trailing columns change the field count per row
bexud: row 7: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
bexud: row 8: fix - mixed line endings appear when files are concatenated
bexud: row 9: warn - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
