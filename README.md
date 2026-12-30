# rupeh

rupeh is a small Python tool for tab audit on text strings: it reads input, reports what it finds, and exits with a clear status code.

rupeh: compact text utility for tab audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: grapheme clusters, not code points, are what users see as characters, and a similarity ratio needs a stated denominator to be comparable.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rupeh input.txt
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N strings |

## Edge cases it handles

- Whitespace includes more than space and tab in Unicode.
- Case folding is not the same as lowercasing for some scripts.
- The longest common subsequence is quadratic in time without pruning.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams strings where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Grapheme clusters, not code points, are what users see as characters. A similarity ratio needs a stated denominator to be comparable. Whitespace includes more than space and tab in Unicode. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. Unicode normalization (NFC vs NFD) changes byte-level comparisons.

## Example report

```
rupeh: string 1: warn - grapheme clusters, not code points, are what users see as ch
rupeh: string 2: fix - a similarity ratio needs a stated denominator to be comparab
rupeh: string 3: warn - whitespace includes more than space and tab in Unicode
rupeh: string 4: fix - case folding is not the same as lowercasing for some scripts
rupeh: string 5: ok - the longest common subsequence is quadratic in time without 
rupeh: string 6: warn - Unicode normalization (NFC vs NFD) changes byte-level compar
rupeh: string 7: fix - grapheme clusters, not code points, are what users see as ch
rupeh: string 8: ok - a similarity ratio needs a stated denominator to be comparab
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
