# padok

padok grew out of a script I kept copying between projects to handle entropy diff in text strings.

padok: compact text utility for entropy diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m padok input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, whitespace includes more than space and tab in Unicode. Second, a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
padok: string 1: ok - whitespace includes more than space and tab in Unicode
padok: string 2: ok - a similarity ratio needs a stated denominator to be comparab
padok: string 3: ok - the longest common subsequence is quadratic in time without 
padok: string 4: fix - grapheme clusters, not code points, are what users see as ch
padok: string 5: warn - case folding is not the same as lowercasing for some scripts
padok: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
padok: string 7: warn - whitespace includes more than space and tab in Unicode
padok: string 8: ok - a similarity ratio needs a stated denominator to be comparab
padok: string 9: ok - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
