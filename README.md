# besul

besul grew out of a script I kept copying between projects to handle xxhash scan in checksums and digests.

besul: compact hash utility for xxhash scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx besul input.hash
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
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, line-ending conversion changes the hash of a text file. Second, hex digests may be upper or lower case for the same value.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker.

## Example report

```
besul: digest 1: warn - line-ending conversion changes the hash of a text file
besul: digest 2: fix - hex digests may be upper or lower case for the same value
besul: digest 3: fix - SRI strings prefix the algorithm name, which plain digests l
besul: digest 4: fix - the same file hashed in text mode on Windows can differ
besul: digest 5: ok - base64 and base64url encodings differ in two characters and 
besul: digest 6: ok - truncated digests are common in UIs but weaker
besul: digest 7: fix - line-ending conversion changes the hash of a text file
besul: digest 8: warn - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
