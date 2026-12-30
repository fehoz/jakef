# kacuk

This repository holds kacuk, a dependency-free TypeScript helper that makes digest fix on checksums and digests predictable.

kacuk: compact hash utility for digest fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that the same file hashed in text mode on Windows can differ.

## Usage

```sh
npx kacuk input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker.

## Example report

```
kacuk: digest 1: warn - line-ending conversion changes the hash of a text file
kacuk: digest 2: fix - the same file hashed in text mode on Windows can differ
kacuk: digest 3: warn - hex digests may be upper or lower case for the same value
kacuk: digest 4: fix - SRI strings prefix the algorithm name, which plain digests l
kacuk: digest 5: fix - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

kacuk only handles digest fix for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
