# topop

topop checks HTTP exchanges for hsts count problems and prints a short, stable report you can diff in CI.

topop: compact http utility for hsts count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m topop input.http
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
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- Redirects drop or keep the method depending on the status code.
- A 304 response carries no body, so validators matter.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
topop: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
topop: request 2: warn - header names are case-insensitive but some proxies still man
topop: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
topop: request 4: warn - redirects drop or keep the method depending on the status co
topop: request 5: ok - a 304 response carries no body, so validators matter
topop: request 6: fix - a CORS preflight is only sent for non-simple methods or head
topop: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
topop: request 8: ok - header names are case-insensitive but some proxies still man
topop: request 9: ok - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
