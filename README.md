# pijam

pijam grew out of a script I kept copying between projects to handle ansi summary in text strings.

pijam: compact text utility for ansi summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Unicode normalization (NFC vs NFD) changes byte-level comparisons. Second, case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m pijam input.txt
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
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Grapheme clusters, not code points, are what users see as characters.
- Whitespace includes more than space and tab in Unicode.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode.

## Example report

```
pijam: string 1: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
pijam: string 2: warn - case folding is not the same as lowercasing for some scripts
pijam: string 3: fix - the longest common subsequence is quadratic in time without 
pijam: string 4: fix - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
