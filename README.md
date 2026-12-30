# zafub

zafub grew out of a script I kept copying between projects to handle delim watch in CSV files.

zafub: compact csv utility for delim watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m zafub input.csv
```

Or from code:

```python
from main import run

status = run(["--fix", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, header names often differ only in case, spaces or punctuation. Second, RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Excel adds a BOM and may use semicolons in some locales.
- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed row; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Excel adds a BOM and may use semicolons in some locales. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
zafub: row 1: ok - header names often differ only in case, spaces or punctuatio
zafub: row 2: fix - RFC 4180 is followed loosely; quoted newlines inside fields 
zafub: row 3: fix - Excel adds a BOM and may use semicolons in some locales
zafub: row 4: warn - mixed line endings appear when files are concatenated
zafub: row 5: ok - empty trailing columns change the field count per row
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

zafub only handles delim watch for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
