# wasut

wasut is a small TypeScript tool for crc stats on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

wasut: compact hash utility for crc stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, truncated digests are common in UIs but weaker. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx wasut input.hash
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
wasut: digest 1: warn - truncated digests are common in UIs but weaker
wasut: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
wasut: digest 3: warn - the same file hashed in text mode on Windows can differ
wasut: digest 4: ok - hex digests may be upper or lower case for the same value
wasut: digest 5: fix - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
