# gejad

gejad is a small Python tool for num fix on CSV files: it reads input, reports what it finds, and exits with a clear status code.

gejad: compact csv utility for num fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gejad input.csv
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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and Excel adds a BOM and may use semicolons in some locales.

## Edge cases it handles

- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation.

## Example report

```
gejad: row 1: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
gejad: row 2: ok - Excel adds a BOM and may use semicolons in some locales
gejad: row 3: ok - numeric-looking IDs lose leading zeros when opened in spread
gejad: row 4: warn - empty trailing columns change the field count per row
gejad: row 5: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
