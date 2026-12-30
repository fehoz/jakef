# mehuf

mehuf is a small Python tool for csp lint on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

mehuf: compact http utility for csp lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m mehuf input.http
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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that redirects drop or keep the method depending on the status code.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
mehuf: request 1: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
mehuf: request 2: ok - redirects drop or keep the method depending on the status co
mehuf: request 3: warn - Vary: Origin is needed when the allowed origin depends on th
mehuf: request 4: ok - header names are case-insensitive but some proxies still man
mehuf: request 5: ok - a 304 response carries no body, so validators matter
mehuf: request 6: ok - a CORS preflight is only sent for non-simple methods or head
mehuf: request 7: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
mehuf: request 8: fix - redirects drop or keep the method depending on the status co
mehuf: request 9: fix - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
