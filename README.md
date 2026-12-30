# mojac

mojac checks HTTP exchanges for retry map problems and prints a short, stable report you can diff in CI.

mojac: compact http utility for retry map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m mojac input.http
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
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because redirects drop or keep the method depending on the status code. A related trap is that a 304 response carries no body, so validators matter.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Vary: Origin is needed when the allowed origin depends on the request.
- A CORS preflight is only sent for non-simple methods or headers.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
mojac: request 1: ok - redirects drop or keep the method depending on the status co
mojac: request 2: warn - a 304 response carries no body, so validators matter
mojac: request 3: warn - header names are case-insensitive but some proxies still man
mojac: request 4: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
mojac: request 5: fix - Vary: Origin is needed when the allowed origin depends on th
mojac: request 6: ok - a CORS preflight is only sent for non-simple methods or head
mojac: request 7: warn - redirects drop or keep the method depending on the status co
mojac: request 8: fix - a 304 response carries no body, so validators matter
mojac: request 9: fix - header names are case-insensitive but some proxies still man
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
