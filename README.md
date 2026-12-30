# nokag

nokag checks text strings for lcs trace problems and prints a short, stable report you can diff in CI.

nokag: compact text utility for lcs trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, case folding is not the same as lowercasing for some scripts. Second, whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m nokag input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
nokag: string 1: warn - case folding is not the same as lowercasing for some scripts
nokag: string 2: warn - whitespace includes more than space and tab in Unicode
nokag: string 3: fix - the longest common subsequence is quadratic in time without 
nokag: string 4: fix - a similarity ratio needs a stated denominator to be comparab
nokag: string 5: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
nokag: string 6: ok - grapheme clusters, not code points, are what users see as ch
nokag: string 7: ok - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
