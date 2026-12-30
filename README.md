# tapax

This repository holds tapax, a dependency-free Python helper that makes cache count on HTTP exchanges predictable.

tapax: compact http utility for cache count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and Vary: Origin is needed when the allowed origin depends on the request.

## Usage

```sh
python -m tapax input.http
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
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.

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
| `--quiet` | print nothing, only set the exit code |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter.

## Example report

```
tapax: request 1: ok - header names are case-insensitive but some proxies still man
tapax: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
tapax: request 3: fix - a CORS preflight is only sent for non-simple methods or head
tapax: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
tapax: request 5: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.

## Scope

tapax only handles cache count for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
