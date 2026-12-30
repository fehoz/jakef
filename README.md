# papum

This repository holds papum, a dependency-free Python helper that makes quote watch on CSV files predictable.

papum: compact csv utility for quote watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because empty trailing columns change the field count per row. A related trap is that numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Usage

```sh
python -m papum input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Excel adds a BOM and may use semicolons in some locales.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated.

## Example report

```
papum: row 1: ok - empty trailing columns change the field count per row
papum: row 2: warn - numeric-looking IDs lose leading zeros when opened in spread
papum: row 3: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
papum: row 4: ok - Excel adds a BOM and may use semicolons in some locales
papum: row 5: warn - header names often differ only in case, spaces or punctuatio
papum: row 6: ok - mixed line endings appear when files are concatenated
papum: row 7: ok - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

papum only handles quote watch for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
