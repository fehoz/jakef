# sixux

sixux is a small Python tool for smart lint on text strings: it reads input, reports what it finds, and exits with a clear status code.

sixux: compact text utility for smart lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m sixux input.txt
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that grapheme clusters, not code points, are what users see as characters.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts.

## Example report

```
sixux: string 1: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
sixux: string 2: fix - grapheme clusters, not code points, are what users see as ch
sixux: string 3: ok - the longest common subsequence is quadratic in time without 
sixux: string 4: ok - whitespace includes more than space and tab in Unicode
sixux: string 5: warn - a similarity ratio needs a stated denominator to be comparab
sixux: string 6: fix - case folding is not the same as lowercasing for some scripts
sixux: string 7: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
