# sezuk

sezuk grew out of a script I kept copying between projects to handle entropy trace in text strings.

sezuk: compact text utility for entropy trace (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m sezuk input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
sezuk: string 1: warn - a similarity ratio needs a stated denominator to be comparab
sezuk: string 2: ok - case folding is not the same as lowercasing for some scripts
sezuk: string 3: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
sezuk: string 4: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
