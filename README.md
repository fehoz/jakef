# hugof

This repository holds hugof, a dependency-free TypeScript helper that makes hmac map on checksums and digests predictable.

hugof: compact hash utility for hmac map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because base64 and base64url encodings differ in two characters and padding. A related trap is that line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hugof input.hash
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
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
hugof: digest 1: fix - base64 and base64url encodings differ in two characters and 
hugof: digest 2: fix - line-ending conversion changes the hash of a text file
hugof: digest 3: warn - the same file hashed in text mode on Windows can differ
hugof: digest 4: fix - hex digests may be upper or lower case for the same value
hugof: digest 5: ok - truncated digests are common in UIs but weaker
hugof: digest 6: warn - SRI strings prefix the algorithm name, which plain digests l
hugof: digest 7: fix - base64 and base64url encodings differ in two characters and 
hugof: digest 8: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
