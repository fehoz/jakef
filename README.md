# ruwew

ruwew is a small Python tool for zero stats on text strings: it reads input, reports what it finds, and exits with a clear status code.

ruwew: compact text utility for zero stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m ruwew input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |

## Why

Two details cause most bugs here. First, grapheme clusters, not code points, are what users see as characters. Second, the longest common subsequence is quadratic in time without pruning.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode.

## Example report

```
ruwew: string 1: warn - grapheme clusters, not code points, are what users see as ch
ruwew: string 2: ok - the longest common subsequence is quadratic in time without 
ruwew: string 3: warn - a similarity ratio needs a stated denominator to be comparab
ruwew: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
ruwew: string 5: fix - case folding is not the same as lowercasing for some scripts
ruwew: string 6: fix - whitespace includes more than space and tab in Unicode
ruwew: string 7: ok - grapheme clusters, not code points, are what users see as ch
ruwew: string 8: ok - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
