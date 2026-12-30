# deheh

deheh is a small Python tool for tls guard on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

deheh: compact http utility for tls guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m deheh input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because a CORS preflight is only sent for non-simple methods or headers. A related trap is that redirects drop or keep the method depending on the status code.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Vary: Origin is needed when the allowed origin depends on the request.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--max N` | stop after N requests |
| `--strict` | fail on the first problem instead of collecting all of them |

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Small pull requests with a test case are welcome.

## Background

A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter.

## Example report

```
deheh: request 1: warn - a CORS preflight is only sent for non-simple methods or head
deheh: request 2: fix - redirects drop or keep the method depending on the status co
deheh: request 3: fix - header names are case-insensitive but some proxies still man
deheh: request 4: ok - Vary: Origin is needed when the allowed origin depends on th
deheh: request 5: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
