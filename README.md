# puwac

This repository holds puwac, a dependency-free Python helper that makes dup lint on CSV files predictable.

puwac: compact csv utility for dup lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m puwac input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because numeric-looking IDs lose leading zeros when opened in spreadsheets. A related trap is that empty trailing columns change the field count per row.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.
- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Header names often differ only in case, spaces or punctuation.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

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

Numeric-looking IDs lose leading zeros when opened in spreadsheets. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. RFC 4180 is followed loosely; quoted newlines inside fields are common. Header names often differ only in case, spaces or punctuation.

## Example report

```
puwac: row 1: ok - numeric-looking IDs lose leading zeros when opened in spread
puwac: row 2: warn - empty trailing columns change the field count per row
puwac: row 3: fix - Excel adds a BOM and may use semicolons in some locales
puwac: row 4: fix - mixed line endings appear when files are concatenated
puwac: row 5: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
