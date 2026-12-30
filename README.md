# cenix

This repository holds cenix, a dependency-free TypeScript helper that makes token report on checksums and digests predictable.

cenix: compact hash utility for token report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and base64 and base64url encodings differ in two characters and padding.

## Usage

```sh
npx cenix input.hash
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
- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.
- SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
cenix: digest 1: fix - line-ending conversion changes the hash of a text file
cenix: digest 2: ok - base64 and base64url encodings differ in two characters and 
cenix: digest 3: warn - hex digests may be upper or lower case for the same value
cenix: digest 4: ok - the same file hashed in text mode on Windows can differ
cenix: digest 5: ok - truncated digests are common in UIs but weaker
cenix: digest 6: ok - SRI strings prefix the algorithm name, which plain digests l
cenix: digest 7: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
