# pazin

pazin checks text strings for tab watch problems and prints a short, stable report you can diff in CI.

pazin: compact text utility for tab watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the longest common subsequence is quadratic in time without pruning, and a similarity ratio needs a stated denominator to be comparable.

## Usage

```sh
python -m pazin input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts.

## Example report

```
pazin: string 1: warn - the longest common subsequence is quadratic in time without 
pazin: string 2: ok - a similarity ratio needs a stated denominator to be comparab
pazin: string 3: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
pazin: string 4: ok - whitespace includes more than space and tab in Unicode
pazin: string 5: ok - grapheme clusters, not code points, are what users see as ch
pazin: string 6: warn - case folding is not the same as lowercasing for some scripts
pazin: string 7: warn - the longest common subsequence is quadratic in time without 
pazin: string 8: ok - a similarity ratio needs a stated denominator to be comparab
pazin: string 9: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
