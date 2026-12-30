# bogor

This repository holds bogor, a dependency-free TypeScript helper that makes b64url trace on checksums and digests predictable.

bogor: compact hash utility for b64url trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx bogor input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value.

## Example report

```
bogor: digest 1: fix - line-ending conversion changes the hash of a text file
bogor: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
bogor: digest 3: ok - truncated digests are common in UIs but weaker
bogor: digest 4: fix - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

bogor only handles b64url trace for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
