# fahuw

fahuw is a small TypeScript tool for crc32 lint on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

fahuw: compact hash utility for crc32 lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and SRI strings prefix the algorithm name, which plain digests lack.

## Usage

```sh
npx fahuw input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
fahuw: digest 1: fix - hex digests may be upper or lower case for the same value
fahuw: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
fahuw: digest 3: ok - truncated digests are common in UIs but weaker
fahuw: digest 4: ok - the same file hashed in text mode on Windows can differ
fahuw: digest 5: ok - line-ending conversion changes the hash of a text file
fahuw: digest 6: fix - base64 and base64url encodings differ in two characters and 
fahuw: digest 7: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
