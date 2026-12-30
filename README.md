# roruj

roruj grew out of a script I kept copying between projects to handle salt trace in checksums and digests.

roruj: compact hash utility for salt trace (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: base64 and base64url encodings differ in two characters and padding, and hex digests may be upper or lower case for the same value.

## Usage

```sh
npx roruj input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ.

## Example report

```
roruj: digest 1: ok - base64 and base64url encodings differ in two characters and 
roruj: digest 2: fix - hex digests may be upper or lower case for the same value
roruj: digest 3: warn - SRI strings prefix the algorithm name, which plain digests l
roruj: digest 4: fix - truncated digests are common in UIs but weaker
roruj: digest 5: ok - line-ending conversion changes the hash of a text file
roruj: digest 6: warn - the same file hashed in text mode on Windows can differ
roruj: digest 7: warn - base64 and base64url encodings differ in two characters and 
roruj: digest 8: warn - hex digests may be upper or lower case for the same value
roruj: digest 9: fix - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

roruj only handles salt trace for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
