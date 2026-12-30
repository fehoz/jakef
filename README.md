# gavam

This repository holds gavam, a dependency-free TypeScript helper that makes blake fix on checksums and digests predictable.

gavam: compact hash utility for blake fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx gavam input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that truncated digests are common in UIs but weaker.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file.

## Example report

```
gavam: digest 1: fix - hex digests may be upper or lower case for the same value
gavam: digest 2: ok - truncated digests are common in UIs but weaker
gavam: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
gavam: digest 4: warn - base64 and base64url encodings differ in two characters and 
gavam: digest 5: fix - the same file hashed in text mode on Windows can differ
gavam: digest 6: warn - line-ending conversion changes the hash of a text file
gavam: digest 7: ok - hex digests may be upper or lower case for the same value
gavam: digest 8: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
