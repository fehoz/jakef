# hofom

hofom is a small TypeScript tool for crc guard on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

hofom: compact hash utility for crc guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: base64 and base64url encodings differ in two characters and padding, and truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hofom input.hash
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
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
hofom: digest 1: fix - base64 and base64url encodings differ in two characters and 
hofom: digest 2: warn - truncated digests are common in UIs but weaker
hofom: digest 3: ok - line-ending conversion changes the hash of a text file
hofom: digest 4: warn - hex digests may be upper or lower case for the same value
hofom: digest 5: fix - the same file hashed in text mode on Windows can differ
hofom: digest 6: warn - SRI strings prefix the algorithm name, which plain digests l
hofom: digest 7: fix - base64 and base64url encodings differ in two characters and 
hofom: digest 8: warn - truncated digests are common in UIs but weaker
hofom: digest 9: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
