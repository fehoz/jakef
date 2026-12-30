# fiwiv

fiwiv is a small Python tool for indent lint on text strings: it reads input, reports what it finds, and exits with a clear status code.

fiwiv: compact text utility for indent lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fiwiv input.txt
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
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because the longest common subsequence is quadratic in time without pruning. A related trap is that Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.
- Case folding is not the same as lowercasing for some scripts.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Small pull requests with a test case are welcome.

## Background

The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Case folding is not the same as lowercasing for some scripts. Whitespace includes more than space and tab in Unicode.

## Example report

```
fiwiv: string 1: fix - the longest common subsequence is quadratic in time without 
fiwiv: string 2: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
fiwiv: string 3: warn - grapheme clusters, not code points, are what users see as ch
fiwiv: string 4: warn - a similarity ratio needs a stated denominator to be comparab
fiwiv: string 5: fix - case folding is not the same as lowercasing for some scripts
fiwiv: string 6: warn - whitespace includes more than space and tab in Unicode
fiwiv: string 7: ok - the longest common subsequence is quadratic in time without 
fiwiv: string 8: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
fiwiv: string 9: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
