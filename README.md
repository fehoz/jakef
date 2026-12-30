# nimib

This repository holds nimib, a dependency-free Python helper that makes unicode trace on text strings predictable.

nimib: compact text utility for unicode trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m nimib input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, grapheme clusters, not code points, are what users see as characters. Second, a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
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

Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning.

## Example report

```
nimib: string 1: fix - grapheme clusters, not code points, are what users see as ch
nimib: string 2: warn - a similarity ratio needs a stated denominator to be comparab
nimib: string 3: ok - whitespace includes more than space and tab in Unicode
nimib: string 4: fix - case folding is not the same as lowercasing for some scripts
nimib: string 5: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
nimib: string 6: ok - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
