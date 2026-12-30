# butoz

butoz checks HTTP exchanges for cache scan problems and prints a short, stable report you can diff in CI.

butoz: compact http utility for cache scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m butoz input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.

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
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code.

## Example report

```
butoz: request 1: warn - a 304 response carries no body, so validators matter
butoz: request 2: ok - header names are case-insensitive but some proxies still man
butoz: request 3: warn - a CORS preflight is only sent for non-simple methods or head
butoz: request 4: ok - Vary: Origin is needed when the allowed origin depends on th
butoz: request 5: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
butoz: request 6: ok - redirects drop or keep the method depending on the status co
butoz: request 7: fix - a 304 response carries no body, so validators matter
butoz: request 8: warn - header names are case-insensitive but some proxies still man
butoz: request 9: warn - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
