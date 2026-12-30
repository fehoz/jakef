# huwar

huwar checks HTTP exchanges for keepalive stats problems and prints a short, stable report you can diff in CI.

huwar: compact http utility for keepalive stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m huwar input.http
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that redirects drop or keep the method depending on the status code.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Header names are case-insensitive but some proxies still mangle them.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
huwar: request 1: ok - a CORS preflight is only sent for non-simple methods or head
huwar: request 2: ok - redirects drop or keep the method depending on the status co
huwar: request 3: warn - a 304 response carries no body, so validators matter
huwar: request 4: warn - header names are case-insensitive but some proxies still man
huwar: request 5: fix - Vary: Origin is needed when the allowed origin depends on th
huwar: request 6: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
huwar: request 7: warn - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
