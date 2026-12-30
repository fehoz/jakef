# dazaz

dazaz checks checksums and digests for crc scan problems and prints a short, stable report you can diff in CI.

dazaz: compact hash utility for crc scan (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: SRI strings prefix the algorithm name, which plain digests lack, and truncated digests are common in UIs but weaker.

## Usage

```sh
npx dazaz input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value.

## Example report

```
dazaz: digest 1: fix - SRI strings prefix the algorithm name, which plain digests l
dazaz: digest 2: fix - truncated digests are common in UIs but weaker
dazaz: digest 3: warn - the same file hashed in text mode on Windows can differ
dazaz: digest 4: warn - line-ending conversion changes the hash of a text file
dazaz: digest 5: ok - base64 and base64url encodings differ in two characters and 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

dazaz only handles crc scan for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
