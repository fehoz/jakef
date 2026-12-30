# wawas

wawas is a small Python tool for cors watch on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

wawas: compact http utility for cors watch (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, header names are case-insensitive but some proxies still mangle them. Second, a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wawas input.http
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
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
wawas: request 1: warn - header names are case-insensitive but some proxies still man
wawas: request 2: warn - a CORS preflight is only sent for non-simple methods or head
wawas: request 3: ok - a 304 response carries no body, so validators matter
wawas: request 4: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
wawas: request 5: ok - redirects drop or keep the method depending on the status co
wawas: request 6: warn - Vary: Origin is needed when the allowed origin depends on th
wawas: request 7: ok - header names are case-insensitive but some proxies still man
wawas: request 8: warn - a CORS preflight is only sent for non-simple methods or head
wawas: request 9: warn - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
