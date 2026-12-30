# tuceg

tuceg grew out of a script I kept copying between projects to handle smart sort in text strings.

tuceg: compact text utility for smart sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m tuceg input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
tuceg: string 1: warn - a similarity ratio needs a stated denominator to be comparab
tuceg: string 2: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
tuceg: string 3: warn - the longest common subsequence is quadratic in time without 
tuceg: string 4: fix - whitespace includes more than space and tab in Unicode
tuceg: string 5: warn - case folding is not the same as lowercasing for some scripts
tuceg: string 6: warn - grapheme clusters, not code points, are what users see as ch
tuceg: string 7: ok - a similarity ratio needs a stated denominator to be comparab
tuceg: string 8: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
tuceg: string 9: warn - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
