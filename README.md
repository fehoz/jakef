# vumeg

This repository holds vumeg, a dependency-free Python helper that makes gzip audit on HTTP exchanges predictable.

vumeg: compact http utility for gzip audit (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, redirects drop or keep the method depending on the status code. Second, Vary: Origin is needed when the allowed origin depends on the request.

## Usage

```sh
python -m vumeg input.http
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
- Header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter.

## Example report

```
vumeg: request 1: ok - redirects drop or keep the method depending on the status co
vumeg: request 2: ok - Vary: Origin is needed when the allowed origin depends on th
vumeg: request 3: warn - a CORS preflight is only sent for non-simple methods or head
vumeg: request 4: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
vumeg: request 5: fix - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.

## Scope

vumeg only handles gzip audit for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
