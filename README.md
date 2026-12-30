# beqij

beqij checks text strings for line fix problems and prints a short, stable report you can diff in CI.

beqij: compact text utility for line fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m beqij input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode.

## Example report

```
beqij: string 1: fix - grapheme clusters, not code points, are what users see as ch
beqij: string 2: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
beqij: string 3: warn - case folding is not the same as lowercasing for some scripts
beqij: string 4: fix - the longest common subsequence is quadratic in time without 
beqij: string 5: warn - a similarity ratio needs a stated denominator to be comparab
beqij: string 6: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
