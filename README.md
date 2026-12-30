# qocet

qocet is a small TypeScript tool for salt map on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

qocet: compact hash utility for salt map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx qocet input.hash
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
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file.

## Example report

```
qocet: digest 1: fix - the same file hashed in text mode on Windows can differ
qocet: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
qocet: digest 3: warn - truncated digests are common in UIs but weaker
qocet: digest 4: fix - base64 and base64url encodings differ in two characters and 
qocet: digest 5: warn - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

qocet only handles salt map for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
