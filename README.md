# hiniq

This repository holds hiniq, a dependency-free Python helper that makes indent score on text strings predictable.

hiniq: compact text utility for indent score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, grapheme clusters, not code points, are what users see as characters.

## Usage

```sh
python -m hiniq input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning.

## Example report

```
hiniq: string 1: warn - a similarity ratio needs a stated denominator to be comparab
hiniq: string 2: ok - grapheme clusters, not code points, are what users see as ch
hiniq: string 3: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
hiniq: string 4: ok - case folding is not the same as lowercasing for some scripts
hiniq: string 5: warn - whitespace includes more than space and tab in Unicode
hiniq: string 6: ok - the longest common subsequence is quadratic in time without 
hiniq: string 7: ok - a similarity ratio needs a stated denominator to be comparab
hiniq: string 8: warn - grapheme clusters, not code points, are what users see as ch
hiniq: string 9: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
