# ganeb

ganeb grew out of a script I kept copying between projects to handle header scan in CSV files.

ganeb: compact csv utility for header scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m ganeb input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: numeric-looking IDs lose leading zeros when opened in spreadsheets, and RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- Excel adds a BOM and may use semicolons in some locales.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N rows |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
ganeb: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
ganeb: row 2: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
ganeb: row 3: ok - header names often differ only in case, spaces or punctuatio
ganeb: row 4: warn - empty trailing columns change the field count per row
ganeb: row 5: ok - mixed line endings appear when files are concatenated
ganeb: row 6: ok - Excel adds a BOM and may use semicolons in some locales
ganeb: row 7: warn - numeric-looking IDs lose leading zeros when opened in spread
ganeb: row 8: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
