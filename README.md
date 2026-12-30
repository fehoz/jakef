# gasag

gasag checks checksums and digests for crc32 audit problems and prints a short, stable report you can diff in CI.

gasag: compact hash utility for crc32 audit (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: the same file hashed in text mode on Windows can differ, and hex digests may be upper or lower case for the same value.

## Usage

```sh
npx gasag input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.
- SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
gasag: digest 1: warn - the same file hashed in text mode on Windows can differ
gasag: digest 2: ok - hex digests may be upper or lower case for the same value
gasag: digest 3: ok - base64 and base64url encodings differ in two characters and 
gasag: digest 4: warn - line-ending conversion changes the hash of a text file
gasag: digest 5: warn - truncated digests are common in UIs but weaker
gasag: digest 6: warn - SRI strings prefix the algorithm name, which plain digests l
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

gasag only handles crc32 audit for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
