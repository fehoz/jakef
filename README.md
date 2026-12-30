# xucev

This repository holds xucev, a dependency-free Python helper that makes cors report on HTTP exchanges predictable.

xucev: compact http utility for cors report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Vary: Origin is needed when the allowed origin depends on the request. A related trap is that redirects drop or keep the method depending on the status code.

## Usage

```sh
python -m xucev input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
xucev: request 1: ok - Vary: Origin is needed when the allowed origin depends on th
xucev: request 2: warn - redirects drop or keep the method depending on the status co
xucev: request 3: warn - a CORS preflight is only sent for non-simple methods or head
xucev: request 4: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

xucev only handles cors report for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
