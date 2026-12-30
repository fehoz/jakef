# muzak

muzak checks HTTP exchanges for keepalive watch problems and prints a short, stable report you can diff in CI.

muzak: compact http utility for keepalive watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m muzak input.http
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.
- Redirects drop or keep the method depending on the status code.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
muzak: request 1: ok - header names are case-insensitive but some proxies still man
muzak: request 2: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
muzak: request 3: fix - a 304 response carries no body, so validators matter
muzak: request 4: ok - Vary: Origin is needed when the allowed origin depends on th
muzak: request 5: warn - redirects drop or keep the method depending on the status co
muzak: request 6: fix - a CORS preflight is only sent for non-simple methods or head
muzak: request 7: warn - header names are case-insensitive but some proxies still man
muzak: request 8: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
