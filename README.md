# ginih

ginih grew out of a script I kept copying between projects to handle slug diff in text strings.

ginih: compact text utility for slug diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, case folding is not the same as lowercasing for some scripts. Second, a similarity ratio needs a stated denominator to be comparable.

## Usage

```sh
python -m ginih input.txt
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
- Whitespace includes more than space and tab in Unicode.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N strings |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. Grapheme clusters, not code points, are what users see as characters. Whitespace includes more than space and tab in Unicode. Unicode normalization (NFC vs NFD) changes byte-level comparisons. The longest common subsequence is quadratic in time without pruning.

## Example report

```
ginih: string 1: fix - case folding is not the same as lowercasing for some scripts
ginih: string 2: ok - a similarity ratio needs a stated denominator to be comparab
ginih: string 3: warn - grapheme clusters, not code points, are what users see as ch
ginih: string 4: fix - whitespace includes more than space and tab in Unicode
ginih: string 5: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
ginih: string 6: fix - the longest common subsequence is quadratic in time without 
ginih: string 7: warn - case folding is not the same as lowercasing for some scripts
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

ginih only handles slug diff for text strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
