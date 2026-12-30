# fodum

fodum is a small TypeScript tool for uuid fix on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

fodum: compact hash utility for uuid fix (typescript)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: hex digests may be upper or lower case for the same value, and base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:fehoz/jakef
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx fodum input.hash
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Truncated digests are common in UIs but weaker.
- Line-ending conversion changes the hash of a text file.
- The same file hashed in text mode on Windows can differ.
- SRI strings prefix the algorithm name, which plain digests lack.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Hex digests may be upper or lower case for the same value. Base64 and base64url encodings differ in two characters and padding. Truncated digests are common in UIs but weaker. Line-ending conversion changes the hash of a text file. The same file hashed in text mode on Windows can differ. SRI strings prefix the algorithm name, which plain digests lack.

## Example report

```
fodum: digest 1: fix - hex digests may be upper or lower case for the same value
fodum: digest 2: ok - base64 and base64url encodings differ in two characters and 
fodum: digest 3: fix - truncated digests are common in UIs but weaker
fodum: digest 4: fix - line-ending conversion changes the hash of a text file
fodum: digest 5: ok - the same file hashed in text mode on Windows can differ
fodum: digest 6: ok - SRI strings prefix the algorithm name, which plain digests l
fodum: digest 7: fix - hex digests may be upper or lower case for the same value
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.
