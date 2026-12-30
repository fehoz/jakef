# witar

witar is a small TypeScript tool for pbkdf trace on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

witar: compact hash utility for pbkdf trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, line-ending conversion changes the hash of a text file. Second, hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx witar input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- The same file hashed in text mode on Windows can differ.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
witar: digest 1: fix - line-ending conversion changes the hash of a text file
witar: digest 2: fix - hex digests may be upper or lower case for the same value
witar: digest 3: ok - base64 and base64url encodings differ in two characters and 
witar: digest 4: fix - truncated digests are common in UIs but weaker
witar: digest 5: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

witar only handles pbkdf trace for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
