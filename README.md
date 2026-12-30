# xizon

xizon grew out of a script I kept copying between projects to handle cors score in HTTP exchanges.

xizon: compact http utility for cors score (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xizon input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: redirects drop or keep the method depending on the status code, and a CORS preflight is only sent for non-simple methods or headers.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
xizon: request 1: warn - redirects drop or keep the method depending on the status co
xizon: request 2: fix - a CORS preflight is only sent for non-simple methods or head
xizon: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
xizon: request 4: fix - a 304 response carries no body, so validators matter
xizon: request 5: ok - Vary: Origin is needed when the allowed origin depends on th
xizon: request 6: ok - header names are case-insensitive but some proxies still man
xizon: request 7: warn - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Errors go to stderr and findings to stdout. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
