# boqix

This repository holds boqix, a dependency-free TypeScript helper that makes uuid count on checksums and digests predictable.

boqix: compact hash utility for uuid count (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx boqix input.hash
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
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and hex digests may be upper or lower case for the same value.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
boqix: digest 1: warn - line-ending conversion changes the hash of a text file
boqix: digest 2: warn - hex digests may be upper or lower case for the same value
boqix: digest 3: ok - truncated digests are common in UIs but weaker
boqix: digest 4: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

boqix only handles uuid count for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
