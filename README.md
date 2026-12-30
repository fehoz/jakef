# wusib

wusib checks HTTP exchanges for mime count problems and prints a short, stable report you can diff in CI.

wusib: compact http utility for mime count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Vary: Origin is needed when the allowed origin depends on the request. Second, header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m wusib input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
wusib: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
wusib: request 2: ok - header names are case-insensitive but some proxies still man
wusib: request 3: fix - a 304 response carries no body, so validators matter
wusib: request 4: fix - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

wusib only handles mime count for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
