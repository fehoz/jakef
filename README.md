# qanuq

This repository holds qanuq, a dependency-free Python helper that makes via score on HTTP exchanges predictable.

qanuq: compact http utility for via score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, header names are case-insensitive but some proxies still mangle them.

## Usage

```sh
python -m qanuq input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.
- A 304 response carries no body, so validators matter.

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
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code.

## Example report

```
qanuq: request 1: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
qanuq: request 2: warn - header names are case-insensitive but some proxies still man
qanuq: request 3: warn - Vary: Origin is needed when the allowed origin depends on th
qanuq: request 4: ok - a CORS preflight is only sent for non-simple methods or head
qanuq: request 5: fix - a 304 response carries no body, so validators matter
qanuq: request 6: ok - redirects drop or keep the method depending on the status co
qanuq: request 7: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
qanuq: request 8: ok - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
