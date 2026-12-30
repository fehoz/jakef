# juvep

juvep is a small TypeScript tool for sri scan on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

juvep: compact hash utility for sri scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx juvep input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
juvep: digest 1: warn - the same file hashed in text mode on Windows can differ
juvep: digest 2: warn - truncated digests are common in UIs but weaker
juvep: digest 3: ok - hex digests may be upper or lower case for the same value
juvep: digest 4: warn - line-ending conversion changes the hash of a text file
juvep: digest 5: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
