# cofer

cofer checks text strings for ngram stats problems and prints a short, stable report you can diff in CI.

cofer: compact text utility for ngram stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: case folding is not the same as lowercasing for some scripts, and grapheme clusters, not code points, are what users see as characters.

## Usage

```sh
python -m cofer input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning.

## Example report

```
cofer: string 1: ok - case folding is not the same as lowercasing for some scripts
cofer: string 2: warn - grapheme clusters, not code points, are what users see as ch
cofer: string 3: warn - whitespace includes more than space and tab in Unicode
cofer: string 4: fix - a similarity ratio needs a stated denominator to be comparab
cofer: string 5: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
cofer: string 6: warn - the longest common subsequence is quadratic in time without 
cofer: string 7: warn - case folding is not the same as lowercasing for some scripts
cofer: string 8: warn - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
