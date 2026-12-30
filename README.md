# vogop

This repository holds vogop, a dependency-free Python helper that makes grapheme score on text strings predictable.

vogop: compact text utility for grapheme score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m vogop input.txt
```

Or from code:

```python
from main import run

status = run(["--strict", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because grapheme clusters, not code points, are what users see as characters. A related trap is that the longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.
- A similarity ratio needs a stated denominator to be comparable.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Grapheme clusters, not code points, are what users see as characters. The longest common subsequence is quadratic in time without pruning. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
vogop: string 1: ok - grapheme clusters, not code points, are what users see as ch
vogop: string 2: fix - the longest common subsequence is quadratic in time without 
vogop: string 3: warn - whitespace includes more than space and tab in Unicode
vogop: string 4: warn - case folding is not the same as lowercasing for some scripts
vogop: string 5: fix - a similarity ratio needs a stated denominator to be comparab
vogop: string 6: ok - Unicode normalization (NFC vs NFD) changes byte-level compar
vogop: string 7: fix - grapheme clusters, not code points, are what users see as ch
vogop: string 8: warn - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
