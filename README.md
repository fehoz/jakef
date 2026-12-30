# wufew

wufew grew out of a script I kept copying between projects to handle delim report in CSV files.

wufew: compact csv utility for delim report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that empty trailing columns change the field count per row.

## Usage

```sh
python -m wufew input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
wufew: row 1: warn - Excel adds a BOM and may use semicolons in some locales
wufew: row 2: fix - empty trailing columns change the field count per row
wufew: row 3: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
wufew: row 4: ok - mixed line endings appear when files are concatenated
wufew: row 5: warn - header names often differ only in case, spaces or punctuatio
wufew: row 6: warn - numeric-looking IDs lose leading zeros when opened in spread
wufew: row 7: ok - Excel adds a BOM and may use semicolons in some locales
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

wufew only handles delim report for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
