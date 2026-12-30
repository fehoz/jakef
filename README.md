# zutid

zutid is a small TypeScript tool for hex score on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

zutid: compact hash utility for hex score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, the same file hashed in text mode on Windows can differ. Second, SRI strings prefix the algorithm name, which plain digests lack.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx zutid input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack. Line-ending conversion changes the hash of a text file. Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker.

## Example report

```
zutid: digest 1: fix - the same file hashed in text mode on Windows can differ
zutid: digest 2: fix - SRI strings prefix the algorithm name, which plain digests l
zutid: digest 3: warn - line-ending conversion changes the hash of a text file
zutid: digest 4: warn - hex digests may be upper or lower case for the same value
zutid: digest 5: fix - base64 and base64url encodings differ in two characters and 
zutid: digest 6: ok - truncated digests are common in UIs but weaker
zutid: digest 7: warn - the same file hashed in text mode on Windows can differ
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
