# cokod

cokod is a small TypeScript tool for uuid map on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

cokod: compact hash utility for uuid map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cokod input.hash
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
cokod: digest 1: warn - the same file hashed in text mode on Windows can differ
cokod: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
cokod: digest 3: ok - truncated digests are common in UIs but weaker
cokod: digest 4: fix - line-ending conversion changes the hash of a text file
cokod: digest 5: ok - hex digests may be upper or lower case for the same value
cokod: digest 6: warn - base64 and base64url encodings differ in two characters and 
cokod: digest 7: warn - the same file hashed in text mode on Windows can differ
cokod: digest 8: warn - SRI strings prefix the algorithm name, which plain digests l
cokod: digest 9: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
