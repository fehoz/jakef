# gutum

gutum grew out of a script I kept copying between projects to handle ragged watch in CSV files.

gutum: compact csv utility for ragged watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Excel adds a BOM and may use semicolons in some locales, and header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gutum input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
gutum: row 1: fix - Excel adds a BOM and may use semicolons in some locales
gutum: row 2: warn - header names often differ only in case, spaces or punctuatio
gutum: row 3: warn - mixed line endings appear when files are concatenated
gutum: row 4: ok - empty trailing columns change the field count per row
gutum: row 5: fix - numeric-looking IDs lose leading zeros when opened in spread
gutum: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
gutum: row 7: ok - Excel adds a BOM and may use semicolons in some locales
gutum: row 8: warn - header names often differ only in case, spaces or punctuatio
gutum: row 9: fix - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
