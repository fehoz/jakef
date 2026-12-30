# xefil

xefil is a small TypeScript tool for b64url stats on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

xefil: compact hash utility for b64url stats (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx xefil input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
xefil: digest 1: ok - hex digests may be upper or lower case for the same value
xefil: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
xefil: digest 3: ok - the same file hashed in text mode on Windows can differ
xefil: digest 4: ok - truncated digests are common in UIs but weaker
xefil: digest 5: warn - line-ending conversion changes the hash of a text file
xefil: digest 6: fix - base64 and base64url encodings differ in two characters and 
xefil: digest 7: warn - hex digests may be upper or lower case for the same value
xefil: digest 8: ok - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
