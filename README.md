# rijaw

This repository holds rijaw, a dependency-free Python helper that makes ansi report on text strings predictable.

rijaw: compact text utility for ansi report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, whitespace includes more than space and tab in Unicode. Second, Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Usage

```sh
python -m rijaw input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- The longest common subsequence is quadratic in time without pruning.
- Case folding is not the same as lowercasing for some scripts.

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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
rijaw: string 1: ok - whitespace includes more than space and tab in Unicode
rijaw: string 2: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
rijaw: string 3: ok - grapheme clusters, not code points, are what users see as ch
rijaw: string 4: ok - the longest common subsequence is quadratic in time without 
rijaw: string 5: ok - case folding is not the same as lowercasing for some scripts
rijaw: string 6: fix - a similarity ratio needs a stated denominator to be comparab
rijaw: string 7: warn - whitespace includes more than space and tab in Unicode
rijaw: string 8: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
rijaw: string 9: warn - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
