# cibuw

This repository holds cibuw, a dependency-free TypeScript helper that makes fnv1a map on checksums and digests predictable.

cibuw: compact hash utility for fnv1a map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because hex digests may be upper or lower case for the same value. A related trap is that SRI strings prefix the algorithm name, which plain digests lack.

## Usage

```sh
npx cibuw input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Line-ending conversion changes the hash of a text file.
- Truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N digests |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. The same file hashed in text mode on Windows can differ. Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding.

## Example report

```
cibuw: digest 1: ok - hex digests may be upper or lower case for the same value
cibuw: digest 2: ok - SRI strings prefix the algorithm name, which plain digests l
cibuw: digest 3: ok - the same file hashed in text mode on Windows can differ
cibuw: digest 4: warn - line-ending conversion changes the hash of a text file
cibuw: digest 5: ok - truncated digests are common in UIs but weaker
cibuw: digest 6: warn - base64 and base64url encodings differ in two characters and 
cibuw: digest 7: warn - hex digests may be upper or lower case for the same value
cibuw: digest 8: fix - SRI strings prefix the algorithm name, which plain digests l
cibuw: digest 9: ok - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

cibuw only handles fnv1a map for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
