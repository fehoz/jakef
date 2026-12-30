# doxus

doxus grew out of a script I kept copying between projects to handle unicode stats in text strings.

doxus: compact text utility for unicode stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m doxus input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because a similarity ratio needs a stated denominator to be comparable. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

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

Small pull requests with a test case are welcome.

## Background

A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts.

## Example report

```
doxus: string 1: fix - a similarity ratio needs a stated denominator to be comparab
doxus: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
doxus: string 3: warn - the longest common subsequence is quadratic in time without 
doxus: string 4: fix - grapheme clusters, not code points, are what users see as ch
doxus: string 5: fix - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
