# tatet

tatet grew out of a script I kept copying between projects to handle num watch in CSV files.

tatet: compact csv utility for num watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tatet input.csv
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because RFC 4180 is followed loosely; quoted newlines inside fields are common. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
tatet: row 1: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
tatet: row 2: ok - numeric-looking IDs lose leading zeros when opened in spread
tatet: row 3: ok - empty trailing columns change the field count per row
tatet: row 4: warn - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

tatet only handles num watch for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
