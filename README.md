# fanak

fanak checks HTTP exchanges for cors audit problems and prints a short, stable report you can diff in CI.

fanak: compact http utility for cors audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m fanak input.http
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
| `--max N` | stop after N requests |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
fanak: request 1: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
fanak: request 2: ok - a CORS preflight is only sent for non-simple methods or head
fanak: request 3: ok - Vary: Origin is needed when the allowed origin depends on th
fanak: request 4: ok - a 304 response carries no body, so validators matter
fanak: request 5: warn - redirects drop or keep the method depending on the status co
fanak: request 6: ok - header names are case-insensitive but some proxies still man
fanak: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
