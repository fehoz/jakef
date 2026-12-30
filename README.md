# gulez

This repository holds gulez, a dependency-free Python helper that makes slug sort on text strings predictable.

gulez: compact text utility for slug sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because a similarity ratio needs a stated denominator to be comparable. A related trap is that case folding is not the same as lowercasing for some scripts.

## Usage

```sh
python -m gulez input.txt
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
- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode.

## Example report

```
gulez: string 1: fix - a similarity ratio needs a stated denominator to be comparab
gulez: string 2: ok - case folding is not the same as lowercasing for some scripts
gulez: string 3: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
gulez: string 4: fix - the longest common subsequence is quadratic in time without 
gulez: string 5: fix - grapheme clusters, not code points, are what users see as ch
gulez: string 6: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

gulez only handles slug sort for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
