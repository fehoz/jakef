# timil

timil grew out of a script I kept copying between projects to handle cache stats in HTTP exchanges.

timil: compact http utility for cache stats (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m timil input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, a CORS preflight is only sent for non-simple methods or headers. Second, a 304 response carries no body, so validators matter.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.
- Redirects drop or keep the method depending on the status code.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
timil: request 1: warn - a CORS preflight is only sent for non-simple methods or head
timil: request 2: ok - a 304 response carries no body, so validators matter
timil: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
timil: request 4: ok - Vary: Origin is needed when the allowed origin depends on th
timil: request 5: fix - redirects drop or keep the method depending on the status co
timil: request 6: fix - header names are case-insensitive but some proxies still man
timil: request 7: fix - a CORS preflight is only sent for non-simple methods or head
timil: request 8: warn - a 304 response carries no body, so validators matter
timil: request 9: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
