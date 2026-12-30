# jizam

This repository holds jizam, a dependency-free Python helper that makes slug summary on text strings predictable.

jizam: compact text utility for slug summary (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: case folding is not the same as lowercasing for some scripts, and the longest common subsequence is quadratic in time without pruning.

## Usage

```sh
python -m jizam input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.
- A similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N strings |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable.

## Example report

```
jizam: string 1: ok - case folding is not the same as lowercasing for some scripts
jizam: string 2: warn - the longest common subsequence is quadratic in time without 
jizam: string 3: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
jizam: string 4: warn - whitespace includes more than space and tab in Unicode
jizam: string 5: ok - grapheme clusters, not code points, are what users see as ch
jizam: string 6: warn - a similarity ratio needs a stated denominator to be comparab
jizam: string 7: ok - case folding is not the same as lowercasing for some scripts
jizam: string 8: fix - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
