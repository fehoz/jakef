# nobil

This repository holds nobil, a dependency-free Python helper that makes vary sort on HTTP exchanges predictable.

nobil: compact http utility for vary sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, a CORS preflight is only sent for non-simple methods or headers.

## Usage

```sh
python -m nobil input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
nobil: request 1: warn - a 304 response carries no body, so validators matter
nobil: request 2: ok - a CORS preflight is only sent for non-simple methods or head
nobil: request 3: warn - header names are case-insensitive but some proxies still man
nobil: request 4: fix - redirects drop or keep the method depending on the status co
nobil: request 5: ok - Vary: Origin is needed when the allowed origin depends on th
nobil: request 6: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
nobil: request 7: warn - a 304 response carries no body, so validators matter
nobil: request 8: fix - a CORS preflight is only sent for non-simple methods or head
nobil: request 9: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
