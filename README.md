# rilig

This repository holds rilig, a dependency-free Python helper that makes eol score on CSV files predictable.

rilig: compact csv utility for eol score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Excel adds a BOM and may use semicolons in some locales. Second, empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rilig input.csv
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
| `--max N` | stop after N rows |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Mixed line endings appear when files are concatenated.
- Header names often differ only in case, spaces or punctuation.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Header names often differ only in case, spaces or punctuation. Numeric-looking IDs lose leading zeros when opened in spreadsheets. RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Example report

```
rilig: row 1: fix - Excel adds a BOM and may use semicolons in some locales
rilig: row 2: ok - empty trailing columns change the field count per row
rilig: row 3: warn - mixed line endings appear when files are concatenated
rilig: row 4: ok - header names often differ only in case, spaces or punctuatio
rilig: row 5: warn - numeric-looking IDs lose leading zeros when opened in spread
rilig: row 6: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
