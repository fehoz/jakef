# dapas

This repository holds dapas, a dependency-free Python helper that makes smart guard on text strings predictable.

dapas: compact text utility for smart guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and case folding is not the same as lowercasing for some scripts.

## Usage

```sh
python -m dapas input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- The longest common subsequence is quadratic in time without pruning.
- Whitespace includes more than space and tab in Unicode.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
dapas: string 1: warn - grapheme clusters, not code points, are what users see as ch
dapas: string 2: fix - case folding is not the same as lowercasing for some scripts
dapas: string 3: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
dapas: string 4: ok - the longest common subsequence is quadratic in time without 
dapas: string 5: ok - whitespace includes more than space and tab in Unicode
dapas: string 6: warn - a similarity ratio needs a stated denominator to be comparab
dapas: string 7: ok - grapheme clusters, not code points, are what users see as ch
dapas: string 8: fix - case folding is not the same as lowercasing for some scripts
dapas: string 9: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
