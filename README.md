# xedew

xedew is a small TypeScript tool for sha1 summary on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

xedew: compact hash utility for sha1 summary (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xedew input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N digests |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file.

## Example report

```
xedew: digest 1: warn - the same file hashed in text mode on Windows can differ
xedew: digest 2: ok - hex digests may be upper or lower case for the same value
xedew: digest 3: ok - base64 and base64url encodings differ in two characters and 
xedew: digest 4: ok - SRI strings prefix the algorithm name, which plain digests l
xedew: digest 5: ok - truncated digests are common in UIs but weaker
xedew: digest 6: fix - line-ending conversion changes the hash of a text file
xedew: digest 7: ok - the same file hashed in text mode on Windows can differ
xedew: digest 8: ok - hex digests may be upper or lower case for the same value
xedew: digest 9: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
