# kelil

This repository holds kelil, a dependency-free Python helper that makes lcs count on text strings predictable.

kelil: compact text utility for lcs count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the longest common subsequence is quadratic in time without pruning, and Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Usage

```sh
python -m kelil input.txt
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
- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
kelil: string 1: warn - the longest common subsequence is quadratic in time without 
kelil: string 2: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
kelil: string 3: ok - grapheme clusters, not code points, are what users see as ch
kelil: string 4: ok - case folding is not the same as lowercasing for some scripts
kelil: string 5: fix - whitespace includes more than space and tab in Unicode
kelil: string 6: ok - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

kelil only handles lcs count for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
