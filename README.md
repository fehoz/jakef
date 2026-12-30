# xeguc

xeguc checks HTTP exchanges for keepalive scan problems and prints a short, stable report you can diff in CI.

xeguc: compact http utility for keepalive scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a 304 response carries no body, so validators matter, and header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xeguc input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- A CORS preflight is only sent for non-simple methods or headers.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
xeguc: request 1: fix - a 304 response carries no body, so validators matter
xeguc: request 2: fix - header names are case-insensitive but some proxies still man
xeguc: request 3: warn - redirects drop or keep the method depending on the status co
xeguc: request 4: fix - a CORS preflight is only sent for non-simple methods or head
xeguc: request 5: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
