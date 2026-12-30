# goxar

goxar checks HTTP exchanges for retry guard problems and prints a short, stable report you can diff in CI.

goxar: compact http utility for retry guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m goxar input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |

## Why

Two details cause most bugs here. First, Vary: Origin is needed when the allowed origin depends on the request. Second, a 304 response carries no body, so validators matter.

## Edge cases it handles

- A CORS preflight is only sent for non-simple methods or headers.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
goxar: request 1: fix - Vary: Origin is needed when the allowed origin depends on th
goxar: request 2: fix - a 304 response carries no body, so validators matter
goxar: request 3: ok - a CORS preflight is only sent for non-simple methods or head
goxar: request 4: ok - Access-Control-Allow-Origin cannot be '*' when credentials a
goxar: request 5: ok - redirects drop or keep the method depending on the status co
goxar: request 6: fix - header names are case-insensitive but some proxies still man
goxar: request 7: ok - Vary: Origin is needed when the allowed origin depends on th
goxar: request 8: ok - a 304 response carries no body, so validators matter
goxar: request 9: ok - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
