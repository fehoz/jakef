# seqet

seqet checks text strings for grapheme sort problems and prints a short, stable report you can diff in CI.

seqet: compact text utility for grapheme sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m seqet input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because case folding is not the same as lowercasing for some scripts. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode.

## Example report

```
seqet: string 1: warn - case folding is not the same as lowercasing for some scripts
seqet: string 2: warn - a similarity ratio needs a stated denominator to be comparab
seqet: string 3: fix - the longest common subsequence is quadratic in time without 
seqet: string 4: fix - grapheme clusters, not code points, are what users see as ch
seqet: string 5: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
seqet: string 6: fix - whitespace includes more than space and tab in Unicode
seqet: string 7: fix - case folding is not the same as lowercasing for some scripts
seqet: string 8: ok - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
