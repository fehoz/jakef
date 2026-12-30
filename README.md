# baxoj

baxoj grew out of a script I kept copying between projects to handle width guard in CSV files.

baxoj: compact csv utility for width guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: RFC 4180 is followed loosely; quoted newlines inside fields are common, and numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m baxoj input.csv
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
| `--max N` | stop after N rows |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Mixed line endings appear when files are concatenated.
- Empty trailing columns change the field count per row.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

RFC 4180 is followed loosely; quoted newlines inside fields are common. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation. Mixed line endings appear when files are concatenated. Empty trailing columns change the field count per row. Excel adds a BOM and may use semicolons in some locales.

## Example report

```
baxoj: row 1: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
baxoj: row 2: warn - numeric-looking IDs lose leading zeros when opened in spread
baxoj: row 3: warn - header names often differ only in case, spaces or punctuatio
baxoj: row 4: fix - mixed line endings appear when files are concatenated
baxoj: row 5: ok - empty trailing columns change the field count per row
baxoj: row 6: fix - Excel adds a BOM and may use semicolons in some locales
baxoj: row 7: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
