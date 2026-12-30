# somab

This repository holds somab, a dependency-free Python helper that makes redirect watch on HTTP exchanges predictable.

somab: compact http utility for redirect watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Vary: Origin is needed when the allowed origin depends on the request. Second, header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m somab input.http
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
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
somab: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
somab: request 2: ok - header names are case-insensitive but some proxies still man
somab: request 3: fix - a 304 response carries no body, so validators matter
somab: request 4: fix - a CORS preflight is only sent for non-simple methods or head
somab: request 5: ok - redirects drop or keep the method depending on the status co
somab: request 6: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
somab: request 7: fix - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
