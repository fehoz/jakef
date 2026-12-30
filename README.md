# rezod

rezod grew out of a script I kept copying between projects to handle hsts map in HTTP exchanges.

rezod: compact http utility for hsts map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m rezod input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.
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
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
rezod: request 1: ok - a CORS preflight is only sent for non-simple methods or head
rezod: request 2: fix - header names are case-insensitive but some proxies still man
rezod: request 3: ok - a 304 response carries no body, so validators matter
rezod: request 4: ok - redirects drop or keep the method depending on the status co
rezod: request 5: warn - Vary: Origin is needed when the allowed origin depends on th
rezod: request 6: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
rezod: request 7: fix - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
