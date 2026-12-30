# nacoc

This repository holds nacoc, a dependency-free Python helper that makes auth scan on HTTP exchanges predictable.

nacoc: compact http utility for auth scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because Access-Control-Allow-Origin cannot be '*' when credentials are included. A related trap is that a CORS preflight is only sent for non-simple methods or headers.

## Usage

```sh
python -m nacoc input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
nacoc: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
nacoc: request 2: fix - a CORS preflight is only sent for non-simple methods or head
nacoc: request 3: warn - a 304 response carries no body, so validators matter
nacoc: request 4: warn - redirects drop or keep the method depending on the status co
nacoc: request 5: fix - Vary: Origin is needed when the allowed origin depends on th
nacoc: request 6: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.

## Scope

nacoc only handles auth scan for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
