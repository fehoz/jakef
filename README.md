# pexud

This repository holds pexud, a dependency-free Python helper that makes zero lint on text strings predictable.

pexud: compact text utility for zero lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a similarity ratio needs a stated denominator to be comparable. Second, the longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m pexud input.txt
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A similarity ratio needs a stated denominator to be comparable. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts.

## Example report

```
pexud: string 1: ok - a similarity ratio needs a stated denominator to be comparab
pexud: string 2: warn - the longest common subsequence is quadratic in time without 
pexud: string 3: ok - whitespace includes more than space and tab in Unicode
pexud: string 4: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
pexud: string 5: warn - grapheme clusters, not code points, are what users see as ch
pexud: string 6: warn - case folding is not the same as lowercasing for some scripts
pexud: string 7: ok - a similarity ratio needs a stated denominator to be comparab
pexud: string 8: fix - the longest common subsequence is quadratic in time without 
pexud: string 9: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
