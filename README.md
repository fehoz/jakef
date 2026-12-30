# bobuz

This repository holds bobuz, a dependency-free Python helper that makes grapheme watch on text strings predictable.

bobuz: compact text utility for grapheme watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m bobuz input.txt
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

- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters.

## Example report

```
bobuz: string 1: fix - a similarity ratio needs a stated denominator to be comparab
bobuz: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
bobuz: string 3: warn - case folding is not the same as lowercasing for some scripts
bobuz: string 4: ok - the longest common subsequence is quadratic in time without 
bobuz: string 5: warn - whitespace includes more than space and tab in Unicode
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
