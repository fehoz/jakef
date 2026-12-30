# hodem

hodem checks checksums and digests for xxhash summary problems and prints a short, stable report you can diff in CI.

hodem: compact hash utility for xxhash summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx hodem input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, truncated digests are common in UIs but weaker. Second, base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ.

## Example report

```
hodem: digest 1: ok - truncated digests are common in UIs but weaker
hodem: digest 2: fix - base64 and base64url encodings differ in two characters and 
hodem: digest 3: fix - SRI strings prefix the algorithm name, which plain digests l
hodem: digest 4: fix - line-ending conversion changes the hash of a text file
hodem: digest 5: warn - hex digests may be upper or lower case for the same value
hodem: digest 6: warn - the same file hashed in text mode on Windows can differ
hodem: digest 7: fix - truncated digests are common in UIs but weaker
hodem: digest 8: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
