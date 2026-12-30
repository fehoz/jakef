# renof

renof is a small TypeScript tool for sha1 lint on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

renof: compact hash utility for sha1 lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx renof input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, base64 and base64url encodings differ in two characters and padding. Second, line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ.

## Example report

```
renof: digest 1: fix - base64 and base64url encodings differ in two characters and 
renof: digest 2: warn - line-ending conversion changes the hash of a text file
renof: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
renof: digest 4: warn - hex digests may be upper or lower case for the same value
renof: digest 5: fix - truncated digests are common in UIs but weaker
renof: digest 6: fix - the same file hashed in text mode on Windows can differ
renof: digest 7: warn - base64 and base64url encodings differ in two characters and 
renof: digest 8: ok - line-ending conversion changes the hash of a text file
renof: digest 9: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
