# zocuw

zocuw is a small Python tool for unicode lint on text strings: it reads input, reports what it finds, and exits with a clear status code.

zocuw: compact text utility for unicode lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Unicode normalization (NFC vs NFD) changes byte-level comparisons, and the longest common subsequence is quadratic in time without pruning.

## Usage

```sh
python -m zocuw input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.
- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts.

## Example report

```
zocuw: string 1: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
zocuw: string 2: ok - the longest common subsequence is quadratic in time without 
zocuw: string 3: fix - grapheme clusters, not code points, are what users see as ch
zocuw: string 4: warn - a similarity ratio needs a stated denominator to be comparab
zocuw: string 5: fix - whitespace includes more than space and tab in Unicode
zocuw: string 6: ok - case folding is not the same as lowercasing for some scripts
zocuw: string 7: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
