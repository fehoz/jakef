# kamef

This repository holds kamef, a dependency-free Python helper that makes smart diff on text strings predictable.

kamef: compact text utility for smart diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m kamef input.txt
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
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.
- Case folding is not the same as lowercasing for some scripts.
- A similarity ratio needs a stated denominator to be comparable.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
kamef: string 1: fix - grapheme clusters, not code points, are what users see as ch
kamef: string 2: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
kamef: string 3: fix - whitespace includes more than space and tab in Unicode
kamef: string 4: fix - the longest common subsequence is quadratic in time without 
kamef: string 5: fix - case folding is not the same as lowercasing for some scripts
kamef: string 6: ok - a similarity ratio needs a stated denominator to be comparab
kamef: string 7: warn - grapheme clusters, not code points, are what users see as ch
kamef: string 8: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
kamef: string 9: ok - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
