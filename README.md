# focub

This repository holds focub, a dependency-free Python helper that makes gzip scan on HTTP exchanges predictable.

focub: compact http utility for gzip scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a CORS preflight is only sent for non-simple methods or headers. Second, redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m focub input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
focub: request 1: warn - a CORS preflight is only sent for non-simple methods or head
focub: request 2: warn - redirects drop or keep the method depending on the status co
focub: request 3: warn - Vary: Origin is needed when the allowed origin depends on th
focub: request 4: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
focub: request 5: ok - a 304 response carries no body, so validators matter
focub: request 6: ok - header names are case-insensitive but some proxies still man
focub: request 7: ok - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
