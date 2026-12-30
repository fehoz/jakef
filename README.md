# fumoj

This repository holds fumoj, a dependency-free Python helper that makes grapheme map on text strings predictable.

fumoj: compact text utility for grapheme map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and whitespace includes more than space and tab in Unicode.

## Usage

```sh
python -m fumoj input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Case folding is not the same as lowercasing for some scripts.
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning.

## Example report

```
fumoj: string 1: ok - grapheme clusters, not code points, are what users see as ch
fumoj: string 2: ok - whitespace includes more than space and tab in Unicode
fumoj: string 3: ok - a similarity ratio needs a stated denominator to be comparab
fumoj: string 4: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
fumoj: string 5: fix - case folding is not the same as lowercasing for some scripts
fumoj: string 6: ok - the longest common subsequence is quadratic in time without 
fumoj: string 7: ok - grapheme clusters, not code points, are what users see as ch
fumoj: string 8: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
