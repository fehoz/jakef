# debet

debet is a small TypeScript tool for merkle sort on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

debet: compact hash utility for merkle sort (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx debet input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ.

## Example report

```
debet: digest 1: fix - hex digests may be upper or lower case for the same value
debet: digest 2: fix - base64 and base64url encodings differ in two characters and 
debet: digest 3: ok - truncated digests are common in UIs but weaker
debet: digest 4: ok - line-ending conversion changes the hash of a text file
debet: digest 5: warn - SRI strings prefix the algorithm name, which plain digests l
debet: digest 6: fix - the same file hashed in text mode on Windows can differ
debet: digest 7: ok - hex digests may be upper or lower case for the same value
debet: digest 8: warn - base64 and base64url encodings differ in two characters and 
debet: digest 9: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
