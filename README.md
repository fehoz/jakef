# badox

badox is a small Python tool for hyphen lint on text strings: it reads input, reports what it finds, and exits with a clear status code.

badox: compact text utility for hyphen lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because whitespace includes more than space and tab in Unicode. A related trap is that case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m badox input.txt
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
- Grapheme clusters, not code points, are what users see as characters.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## FAQ

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Does it change my text strings?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
badox: string 1: ok - whitespace includes more than space and tab in Unicode
badox: string 2: warn - case folding is not the same as lowercasing for some scripts
badox: string 3: warn - the longest common subsequence is quadratic in time without 
badox: string 4: warn - a similarity ratio needs a stated denominator to be comparab
badox: string 5: ok - grapheme clusters, not code points, are what users see as ch
badox: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
badox: string 7: warn - whitespace includes more than space and tab in Unicode
badox: string 8: fix - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
