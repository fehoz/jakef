# hogaj

hogaj grew out of a script I kept copying between projects to handle type lint in CSV files.

hogaj: compact csv utility for type lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Excel adds a BOM and may use semicolons in some locales. Second, header names often differ only in case, spaces or punctuation.

## Usage

```sh
python -m hogaj input.csv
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
- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N rows |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row.

## Example report

```
hogaj: row 1: fix - Excel adds a BOM and may use semicolons in some locales
hogaj: row 2: warn - header names often differ only in case, spaces or punctuatio
hogaj: row 3: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
hogaj: row 4: warn - mixed line endings appear when files are concatenated
hogaj: row 5: fix - numeric-looking IDs lose leading zeros when opened in spread
hogaj: row 6: fix - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

hogaj only handles type lint for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
