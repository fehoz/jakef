# tirut

This repository holds tirut, a dependency-free TypeScript helper that makes digest lint on checksums and digests predictable.

tirut: compact hash utility for digest lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, SRI strings prefix the algorithm name, which plain digests lack. Second, truncated digests are common in UIs but weaker.

## Usage

```sh
npx tirut input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value.

## Example report

```
tirut: digest 1: warn - SRI strings prefix the algorithm name, which plain digests l
tirut: digest 2: ok - truncated digests are common in UIs but weaker
tirut: digest 3: ok - base64 and base64url encodings differ in two characters and 
tirut: digest 4: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

tirut only handles digest lint for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
