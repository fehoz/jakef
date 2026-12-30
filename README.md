# moweg

moweg checks text strings for bidi sort problems and prints a short, stable report you can diff in CI.

moweg: compact text utility for bidi sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, whitespace includes more than space and tab in Unicode. Second, case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m moweg input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
moweg: string 1: fix - whitespace includes more than space and tab in Unicode
moweg: string 2: warn - case folding is not the same as lowercasing for some scripts
moweg: string 3: warn - the longest common subsequence is quadratic in time without 
moweg: string 4: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
moweg: string 5: fix - grapheme clusters, not code points, are what users see as ch
moweg: string 6: warn - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
