# bacob

bacob grew out of a script I kept copying between projects to handle hmac lint in checksums and digests.

bacob: compact hash utility for hmac lint (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx bacob input.hash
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value.

## Example report

```
bacob: digest 1: ok - the same file hashed in text mode on Windows can differ
bacob: digest 2: fix - base64 and base64url encodings differ in two characters and 
bacob: digest 3: ok - line-ending conversion changes the hash of a text file
bacob: digest 4: ok - SRI strings prefix the algorithm name, which plain digests l
bacob: digest 5: fix - truncated digests are common in UIs but weaker
bacob: digest 6: fix - hex digests may be upper or lower case for the same value
bacob: digest 7: fix - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
