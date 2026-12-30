# caris

caris checks checksums and digests for merkle report problems and prints a short, stable report you can diff in CI.

caris: compact hash utility for merkle report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx caris input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- The same file hashed in text mode on Windows can differ.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ.

## Example report

```
caris: digest 1: fix - line-ending conversion changes the hash of a text file
caris: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
caris: digest 3: warn - hex digests may be upper or lower case for the same value
caris: digest 4: ok - truncated digests are common in UIs but weaker
caris: digest 5: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
