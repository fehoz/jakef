# zezow

zezow is a small TypeScript tool for crc report on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

zezow: compact hash utility for crc report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because truncated digests are common in UIs but weaker. A related trap is that hex digests may be upper or lower case for the same value.

## Usage

```sh
npx zezow input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- The same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N digests |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Truncated digests are common in UIs but weaker. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ.

## Example report

```
zezow: digest 1: warn - truncated digests are common in UIs but weaker
zezow: digest 2: warn - hex digests may be upper or lower case for the same value
zezow: digest 3: ok - base64 and base64url encodings differ in two characters and 
zezow: digest 4: warn - line-ending conversion changes the hash of a text file
zezow: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
zezow: digest 6: ok - the same file hashed in text mode on Windows can differ
zezow: digest 7: ok - truncated digests are common in UIs but weaker
zezow: digest 8: warn - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

zezow only handles crc report for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
