# hixif

This repository holds hixif, a dependency-free TypeScript helper that makes digest summary on checksums and digests predictable.

hixif: compact hash utility for digest summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hixif input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
hixif: digest 1: warn - hex digests may be upper or lower case for the same value
hixif: digest 2: fix - the same file hashed in text mode on Windows can differ
hixif: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
hixif: digest 4: fix - line-ending conversion changes the hash of a text file
hixif: digest 5: warn - truncated digests are common in UIs but weaker
hixif: digest 6: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
