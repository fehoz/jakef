# xelug

xelug is a small TypeScript tool for crc32 summary on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

xelug: compact hash utility for crc32 summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xelug input.hash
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
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: truncated digests are common in UIs but weaker, and hex digests may be upper or lower case for the same value.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ.

## Example report

```
xelug: digest 1: warn - truncated digests are common in UIs but weaker
xelug: digest 2: warn - hex digests may be upper or lower case for the same value
xelug: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
xelug: digest 4: warn - base64 and base64url encodings differ in two characters and 
xelug: digest 5: ok - line-ending conversion changes the hash of a text file
xelug: digest 6: fix - the same file hashed in text mode on Windows can differ
xelug: digest 7: ok - truncated digests are common in UIs but weaker
xelug: digest 8: warn - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
