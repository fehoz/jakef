# herap

This repository holds herap, a dependency-free Python helper that makes line lint on text strings predictable.

herap: compact text utility for line lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a similarity ratio needs a stated denominator to be comparable, and whitespace includes more than space and tab in Unicode.

## Usage

```sh
python -m herap input.txt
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
- Case folding is not the same as lowercasing for some scripts.
- Grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N strings |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
herap: string 1: ok - a similarity ratio needs a stated denominator to be comparab
herap: string 2: fix - whitespace includes more than space and tab in Unicode
herap: string 3: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
herap: string 4: ok - the longest common subsequence is quadratic in time without 
herap: string 5: warn - case folding is not the same as lowercasing for some scripts
herap: string 6: ok - grapheme clusters, not code points, are what users see as ch
herap: string 7: warn - a similarity ratio needs a stated denominator to be comparab
herap: string 8: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
