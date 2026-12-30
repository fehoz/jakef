# dapac

dapac checks HTTP exchanges for auth report problems and prints a short, stable report you can diff in CI.

dapac: compact http utility for auth report (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: redirects drop or keep the method depending on the status code, and Vary: Origin is needed when the allowed origin depends on the request.

## Usage

```sh
python -m dapac input.http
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
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
dapac: request 1: ok - redirects drop or keep the method depending on the status co
dapac: request 2: fix - Vary: Origin is needed when the allowed origin depends on th
dapac: request 3: warn - a 304 response carries no body, so validators matter
dapac: request 4: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
dapac: request 5: warn - header names are case-insensitive but some proxies still man
dapac: request 6: fix - a CORS preflight is only sent for non-simple methods or head
dapac: request 7: warn - redirects drop or keep the method depending on the status co
dapac: request 8: fix - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
