# biwun

biwun checks checksums and digests for blake diff problems and prints a short, stable report you can diff in CI.

biwun: compact hash utility for blake diff (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx biwun input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file.

## Example report

```
biwun: digest 1: fix - the same file hashed in text mode on Windows can differ
biwun: digest 2: warn - SRI strings prefix the algorithm name, which plain digests l
biwun: digest 3: fix - truncated digests are common in UIs but weaker
biwun: digest 4: ok - hex digests may be upper or lower case for the same value
biwun: digest 5: warn - base64 and base64url encodings differ in two characters and 
biwun: digest 6: fix - line-ending conversion changes the hash of a text file
biwun: digest 7: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
