# butaj

butaj checks text strings for ngram trace problems and prints a short, stable report you can diff in CI.

butaj: compact text utility for ngram trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m butaj input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode.

## Example report

```
butaj: string 1: ok - a similarity ratio needs a stated denominator to be comparab
butaj: string 2: ok - grapheme clusters, not code points, are what users see as ch
butaj: string 3: fix - the longest common subsequence is quadratic in time without 
butaj: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
butaj: string 5: ok - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
