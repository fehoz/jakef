# zirac

This repository holds zirac, a dependency-free Python helper that makes tls diff on HTTP exchanges predictable.

zirac: compact http utility for tls diff (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m zirac input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N requests |

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that a CORS preflight is only sent for non-simple methods or headers.

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- Header names are case-insensitive but some proxies still mangle them.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter.

## Example report

```
zirac: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
zirac: request 2: fix - a CORS preflight is only sent for non-simple methods or head
zirac: request 3: fix - redirects drop or keep the method depending on the status co
zirac: request 4: fix - header names are case-insensitive but some proxies still man
zirac: request 5: ok - Vary: Origin is needed when the allowed origin depends on th
zirac: request 6: fix - a 304 response carries no body, so validators matter
zirac: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
zirac: request 8: warn - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
