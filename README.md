# wafov

wafov grew out of a script I kept copying between projects to handle redirect sort in HTTP exchanges.

wafov: compact http utility for redirect sort (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Usage

```sh
python -m wafov input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter.

## Example report

```
wafov: request 1: ok - a CORS preflight is only sent for non-simple methods or head
wafov: request 2: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
wafov: request 3: warn - redirects drop or keep the method depending on the status co
wafov: request 4: ok - Vary: Origin is needed when the allowed origin depends on th
wafov: request 5: fix - header names are case-insensitive but some proxies still man
wafov: request 6: warn - a 304 response carries no body, so validators matter
wafov: request 7: ok - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
