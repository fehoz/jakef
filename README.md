# dadet

dadet grew out of a script I kept copying between projects to handle hsts score in HTTP exchanges.

dadet: compact http utility for hsts score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Vary: Origin is needed when the allowed origin depends on the request. A related trap is that redirects drop or keep the method depending on the status code.

## Usage

```sh
python -m dadet input.http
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
- A 304 response carries no body, so validators matter.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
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
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
dadet: request 1: fix - Vary: Origin is needed when the allowed origin depends on th
dadet: request 2: fix - redirects drop or keep the method depending on the status co
dadet: request 3: ok - a CORS preflight is only sent for non-simple methods or head
dadet: request 4: ok - a 304 response carries no body, so validators matter
dadet: request 5: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
dadet: request 6: warn - header names are case-insensitive but some proxies still man
dadet: request 7: warn - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
