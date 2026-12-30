# lileb

This repository holds lileb, a dependency-free TypeScript helper that makes hmac audit on checksums and digests predictable.

lileb: compact hash utility for hmac audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lileb input.hash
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
| `--report json` | print findings as one JSON object per line |

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that truncated digests are common in UIs but weaker.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value.

## Example report

```
lileb: digest 1: fix - the same file hashed in text mode on Windows can differ
lileb: digest 2: ok - truncated digests are common in UIs but weaker
lileb: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
lileb: digest 4: warn - line-ending conversion changes the hash of a text file
lileb: digest 5: warn - base64 and base64url encodings differ in two characters and 
lileb: digest 6: ok - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
