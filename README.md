# rudul

rudul is a small TypeScript tool for b64url score on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

rudul: compact hash utility for b64url score (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx rudul input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because the same file hashed in text mode on Windows can differ. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Line-ending conversion changes the hash of a text file.
- SRI strings prefix the algorithm name, which plain digests lack.
- Base64 and base64url encodings differ in two characters and padding.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N digests |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

The same file hashed in text mode on Windows can differ. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. SRI strings prefix the algorithm name, which plain digests lack. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value.

## Example report

```
rudul: digest 1: fix - the same file hashed in text mode on Windows can differ
rudul: digest 2: ok - truncated digests are common in UIs but weaker
rudul: digest 3: fix - line-ending conversion changes the hash of a text file
rudul: digest 4: warn - SRI strings prefix the algorithm name, which plain digests l
rudul: digest 5: fix - base64 and base64url encodings differ in two characters and 
rudul: digest 6: warn - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

rudul only handles b64url score for checksums and digests. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
