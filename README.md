# giqor

giqor is a small Python tool for retry lint on HTTP exchanges: it reads input, reports what it finds, and exits with a clear status code.

giqor: compact http utility for retry lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m giqor input.http
```

Or from code:

```python
from main import run

status = run(["--fix", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: header names are case-insensitive but some proxies still mangle them, and Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Header names are case-insensitive but some proxies still mangle them. Vary: Origin is needed when the allowed origin depends on the request. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Example report

```
giqor: request 1: ok - header names are case-insensitive but some proxies still man
giqor: request 2: warn - Vary: Origin is needed when the allowed origin depends on th
giqor: request 3: warn - redirects drop or keep the method depending on the status co
giqor: request 4: warn - a 304 response carries no body, so validators matter
giqor: request 5: fix - a CORS preflight is only sent for non-simple methods or head
giqor: request 6: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
giqor: request 7: warn - header names are case-insensitive but some proxies still man
giqor: request 8: warn - Vary: Origin is needed when the allowed origin depends on th
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
