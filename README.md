# ninin

ninin grew out of a script I kept copying between projects to handle entropy sort in text strings.

ninin: compact text utility for entropy sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, grapheme clusters, not code points, are what users see as characters. Second, case folding is not the same as lowercasing for some scripts.

## Usage

```sh
python -m ninin input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The longest common subsequence is quadratic in time without pruning.
- A similarity ratio needs a stated denominator to be comparable.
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
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Grapheme clusters, not code points, are what users see as characters. Case folding is not the same as lowercasing for some scripts. The longest common subsequence is quadratic in time without pruning. A similarity ratio needs a stated denominator to be comparable. Unicode normalization (NFC vs NFD) changes byte-level comparisons. Whitespace includes more than space and tab in Unicode.

## Example report

```
ninin: string 1: ok - grapheme clusters, not code points, are what users see as ch
ninin: string 2: warn - case folding is not the same as lowercasing for some scripts
ninin: string 3: ok - the longest common subsequence is quadratic in time without 
ninin: string 4: fix - a similarity ratio needs a stated denominator to be comparab
ninin: string 5: fix - Unicode normalization (NFC vs NFD) changes byte-level compar
ninin: string 6: ok - whitespace includes more than space and tab in Unicode
ninin: string 7: fix - grapheme clusters, not code points, are what users see as ch
ninin: string 8: warn - case folding is not the same as lowercasing for some scripts
ninin: string 9: warn - the longest common subsequence is quadratic in time without 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
