# makot

makot is a small Python tool for cookie count on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

makot: compact http utility for cookie count (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a 304 response carries no body, so validators matter, and Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m makot input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--stdin` | read from standard input instead of a file |
| `--report json` | print findings as one JSON object per line |

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code.

## Example report

```
makot: request 1: warn - a 304 response carries no body, so validators matter
makot: request 2: ok - Vary: Origin is needed when the allowed origin depends on th
makot: request 3: warn - a CORS preflight is only sent for non-simple methods or head
makot: request 4: ok - header names are case-insensitive but some proxies still man
makot: request 5: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
makot: request 6: ok - redirects drop or keep the method depending on the status co
makot: request 7: ok - a 304 response carries no body, so validators matter
makot: request 8: warn - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
