# vihut

This repository holds vihut, a dependency-free TypeScript helper that makes sri guard on checksums and digests predictable.

vihut: compact hash utility for sri guard (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: line-ending conversion changes the hash of a text file, and base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx vihut input.hash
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
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
vihut: digest 1: warn - line-ending conversion changes the hash of a text file
vihut: digest 2: warn - base64 and base64url encodings differ in two characters and 
vihut: digest 3: warn - the same file hashed in text mode on Windows can differ
vihut: digest 4: warn - truncated digests are common in UIs but weaker
vihut: digest 5: warn - hex digests may be upper or lower case for the same value
vihut: digest 6: ok - SRI strings prefix the algorithm name, which plain digests l
vihut: digest 7: warn - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
