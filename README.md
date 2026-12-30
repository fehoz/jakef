# puqek

puqek grew out of a script I kept copying between projects to handle escape sort in CSV files.

puqek: compact csv utility for escape sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Excel adds a BOM and may use semicolons in some locales. A related trap is that RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Usage

```sh
python -m puqek input.csv
```

Or from code:

```python
from main import run

status = run(["--report", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.
- Numeric-looking IDs lose leading zeros when opened in spreadsheets.
- Header names often differ only in case, spaces or punctuation.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Excel adds a BOM and may use semicolons in some locales. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets. Header names often differ only in case, spaces or punctuation.

## Example report

```
puqek: row 1: warn - Excel adds a BOM and may use semicolons in some locales
puqek: row 2: ok - RFC 4180 is followed loosely; quoted newlines inside fields 
puqek: row 3: warn - empty trailing columns change the field count per row
puqek: row 4: ok - mixed line endings appear when files are concatenated
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

puqek only handles escape sort for CSV files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
