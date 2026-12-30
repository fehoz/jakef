# hemim

hemim checks checksums and digests for uuid sort problems and prints a short, stable report you can diff in CI.

hemim: compact hash utility for uuid sort (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx hemim input.hash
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
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
hemim: digest 1: warn - line-ending conversion changes the hash of a text file
hemim: digest 2: ok - the same file hashed in text mode on Windows can differ
hemim: digest 3: warn - base64 and base64url encodings differ in two characters and 
hemim: digest 4: fix - SRI strings prefix the algorithm name, which plain digests l
hemim: digest 5: ok - hex digests may be upper or lower case for the same value
hemim: digest 6: fix - truncated digests are common in UIs but weaker
hemim: digest 7: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
