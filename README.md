# hegud

hegud is a small Python tool for auth lint on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

hegud: compact http utility for auth lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m hegud input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a 304 response carries no body, so validators matter. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Small pull requests with a test case are welcome.

## Background

A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
hegud: request 1: warn - a 304 response carries no body, so validators matter
hegud: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
hegud: request 3: fix - a CORS preflight is only sent for non-simple methods or head
hegud: request 4: warn - header names are case-insensitive but some proxies still man
hegud: request 5: ok - redirects drop or keep the method depending on the status co
hegud: request 6: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
hegud: request 7: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
