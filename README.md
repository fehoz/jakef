# saviz

saviz is a small Python tool for row score on CSV files: it reads input, reports what it finds, and exits with a clear status code.

saviz: compact csv utility for row score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names often differ only in case, spaces or punctuation, and empty trailing columns change the field count per row.

## Usage

```sh
python -m saviz input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N rows |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
saviz: row 1: ok - header names often differ only in case, spaces or punctuatio
saviz: row 2: ok - empty trailing columns change the field count per row
saviz: row 3: warn - Excel adds a BOM and may use semicolons in some locales
saviz: row 4: ok - mixed line endings appear when files are concatenated
saviz: row 5: ok - numeric-looking IDs lose leading zeros when opened in spread
saviz: row 6: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

saviz only handles row score for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
