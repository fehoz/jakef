# dasos

dasos checks text strings for unicode summary problems and prints a short, stable report you can diff in CI.

dasos: compact text utility for unicode summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that grapheme clusters, not code points, are what users see as characters.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m dasos input.txt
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
| `--max N` | stop after N strings |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.
- Whitespace includes more than space and tab in Unicode.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode. The longest common subsequence is quadratic in time without pruning.

## Example report

```
dasos: string 1: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
dasos: string 2: warn - grapheme clusters, not code points, are what users see as ch
dasos: string 3: warn - a similarity ratio needs a stated denominator to be comparab
dasos: string 4: warn - case folding is not the same as lowercasing for some scripts
dasos: string 5: warn - whitespace includes more than space and tab in Unicode
dasos: string 6: warn - the longest common subsequence is quadratic in time without 
dasos: string 7: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
