# rirap

rirap is a small Python tool for keepalive map on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

rirap: compact http utility for keepalive map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m rirap input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, header names are case-insensitive but some proxies still mangle them. Second, a 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code.

## Example report

```
rirap: request 1: warn - header names are case-insensitive but some proxies still man
rirap: request 2: warn - a 304 response carries no body, so validators matter
rirap: request 3: warn - Vary: Origin is needed when the allowed origin depends on th
rirap: request 4: ok - a CORS preflight is only sent for non-simple methods or head
rirap: request 5: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
rirap: request 6: fix - redirects drop or keep the method depending on the status co
rirap: request 7: warn - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
