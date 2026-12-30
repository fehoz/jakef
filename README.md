# kijib

kijib checks text strings for hyphen report problems and prints a short, stable report you can diff in CI.

kijib: compact text utility for hyphen report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m kijib input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: whitespace includes more than space and tab in Unicode, and the longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.
- Grapheme clusters, not code points, are what users see as characters.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
kijib: string 1: warn - whitespace includes more than space and tab in Unicode
kijib: string 2: fix - the longest common subsequence is quadratic in time without 
kijib: string 3: warn - a similarity ratio needs a stated denominator to be comparab
kijib: string 4: warn - case folding is not the same as lowercasing for some scripts
kijib: string 5: fix - grapheme clusters, not code points, are what users see as ch
kijib: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
kijib: string 7: warn - whitespace includes more than space and tab in Unicode
kijib: string 8: warn - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
