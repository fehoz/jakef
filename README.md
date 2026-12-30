# tusix

tusix checks checksums and digests for hex watch problems and prints a short, stable report you can diff in CI.

tusix: compact hash utility for hex watch (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that the same file hashed in text mode on Windows can differ.

## Usage

```sh
npx tusix input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Truncated digests are common in UIs but weaker.
- Base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
tusix: digest 1: fix - line-ending conversion changes the hash of a text file
tusix: digest 2: warn - the same file hashed in text mode on Windows can differ
tusix: digest 3: ok - hex digests may be upper or lower case for the same value
tusix: digest 4: ok - truncated digests are common in UIs but weaker
tusix: digest 5: fix - base64 and base64url encodings differ in two characters and 
tusix: digest 6: fix - SRI strings prefix the algorithm name, which plain digests l
tusix: digest 7: ok - line-ending conversion changes the hash of a text file
tusix: digest 8: ok - the same file hashed in text mode on Windows can differ
tusix: digest 9: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

tusix only handles hex watch for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
