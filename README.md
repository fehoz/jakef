# curak

curak is a small Python tool for tab guard on text strings: it reads input, reports what it finds, and exits with a clear status code.

curak: compact text utility for tab guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m curak input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Unicode normalization (NFC vs NFD) changes byte-level comparisons. Second, whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
curak: string 1: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
curak: string 2: warn - whitespace includes more than space and tab in Unicode
curak: string 3: warn - grapheme clusters, not code points, are what users see as ch
curak: string 4: fix - case folding is not the same as lowercasing for some scripts
curak: string 5: warn - the longest common subsequence is quadratic in time without 
curak: string 6: fix - a similarity ratio needs a stated denominator to be comparab
curak: string 7: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
curak: string 8: warn - whitespace includes more than space and tab in Unicode
curak: string 9: ok - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
