# sisag

sisag grew out of a script I kept copying between projects to handle sha256 map in checksums and digests.

sisag: compact hash utility for sha256 map (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
npx sisag input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that truncated digests are common in UIs but weaker.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Hex digests may be upper or lower case for the same value.
- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

It does not try to repair every malformed digest; it reports what it cannot handle.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my checksums and digests?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

Line-ending conversion changes the hash of a text file. Truncated digests are common in UIs but weaker. Base64 and base64url encodings differ in two characters and padding. Hex digests may be upper or lower case for the same value. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
sisag: digest 1: fix - line-ending conversion changes the hash of a text file
sisag: digest 2: fix - truncated digests are common in UIs but weaker
sisag: digest 3: fix - base64 and base64url encodings differ in two characters and 
sisag: digest 4: warn - hex digests may be upper or lower case for the same value
sisag: digest 5: fix - the same file hashed in text mode on Windows can differ
sisag: digest 6: ok - SRI strings prefix the algorithm name, which plain digests l
sisag: digest 7: ok - line-ending conversion changes the hash of a text file
sisag: digest 8: ok - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
