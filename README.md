# jevax

jevax is a small Python tool for sentence fix on text strings: it reads input, reports what it finds, and exits with a clear status code.

jevax: compact text utility for sentence fix (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m jevax input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because Unicode normalization (NFC vs NFD) changes byte-level comparisons. A related trap is that a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Grapheme clusters, not code points, are what users see as characters.
- Case folding is not the same as lowercasing for some scripts.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N strings |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed string; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Unicode normalization (NFC vs NFD) changes byte-level comparisons. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning.

## Example report

```
jevax: string 1: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
jevax: string 2: ok - a similarity ratio needs a stated denominator to be comparab
jevax: string 3: warn - whitespace includes more than space and tab in Unicode
jevax: string 4: fix - grapheme clusters, not code points, are what users see as ch
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
