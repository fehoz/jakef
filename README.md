# zibuh

zibuh is a small Python tool for unicode guard on text strings: it reads input, reports what it finds, and exits with a clear status code.

zibuh: compact text utility for unicode guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zibuh input.txt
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
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Grapheme clusters, not code points, are what users see as characters.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
zibuh: string 1: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
zibuh: string 2: warn - whitespace includes more than space and tab in Unicode
zibuh: string 3: fix - case folding is not the same as lowercasing for some scripts
zibuh: string 4: warn - the longest common subsequence is quadratic in time without 
zibuh: string 5: fix - a similarity ratio needs a stated denominator to be comparab
zibuh: string 6: warn - grapheme clusters, not code points, are what users see as ch
zibuh: string 7: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
