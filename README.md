# wakov

wakov checks checksums and digests for salt count problems and prints a short, stable report you can diff in CI.

wakov: compact hash utility for salt count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, hex digests may be upper or lower case for the same value. Second, the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wakov input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file.

## Example report

```
wakov: digest 1: warn - hex digests may be upper or lower case for the same value
wakov: digest 2: fix - the same file hashed in text mode on Windows can differ
wakov: digest 3: fix - base64 and base64url encodings differ in two characters and 
wakov: digest 4: ok - truncated digests are common in UIs but weaker
wakov: digest 5: ok - SRI strings prefix the algorithm name, which plain digests l
wakov: digest 6: ok - line-ending conversion changes the hash of a text file
wakov: digest 7: fix - hex digests may be upper or lower case for the same value
wakov: digest 8: warn - the same file hashed in text mode on Windows can differ
wakov: digest 9: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
