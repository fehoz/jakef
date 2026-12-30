# xisav

This repository holds xisav, a dependency-free Python helper that makes vary watch on HTTP exchanges predictable.

xisav: compact http utility for vary watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because header names are case-insensitive but some proxies still mangle them. A related trap is that redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xisav input.http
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
xisav: request 1: fix - header names are case-insensitive but some proxies still man
xisav: request 2: fix - redirects drop or keep the method depending on the status co
xisav: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
xisav: request 4: warn - a CORS preflight is only sent for non-simple methods or head
xisav: request 5: ok - a 304 response carries no body, so validators matter
xisav: request 6: warn - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
