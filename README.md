# cixud

cixud checks checksums and digests for etag report problems and prints a short, stable report you can diff in CI.

cixud: compact hash utility for etag report (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because base64 and base64url encodings differ in two characters and padding. A related trap is that the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx cixud input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |

## Edge cases it handles

- SRI strings prefix the algorithm name, which plain digests lack.
- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Truncated digests are common in UIs but weaker.

## Example report

```
cixud: digest 1: warn - base64 and base64url encodings differ in two characters and 
cixud: digest 2: warn - the same file hashed in text mode on Windows can differ
cixud: digest 3: ok - SRI strings prefix the algorithm name, which plain digests l
cixud: digest 4: ok - line-ending conversion changes the hash of a text file
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

cixud only handles etag report for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
