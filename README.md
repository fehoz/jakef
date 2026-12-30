# jocid

This repository holds jocid, a dependency-free Python helper that makes sentence count on text strings predictable.

jocid: compact text utility for sentence count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m jocid input.txt
```

Or from code:

```python
from main import run

status = run(["--report", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because the longest common subsequence is quadratic in time without pruning. A related trap is that case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The longest common subsequence is quadratic in time without pruning. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
jocid: string 1: fix - the longest common subsequence is quadratic in time without 
jocid: string 2: ok - case folding is not the same as lowercasing for some scripts
jocid: string 3: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
jocid: string 4: fix - whitespace includes more than space and tab in Unicode
jocid: string 5: warn - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
