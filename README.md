# nokaj

This repository holds nokaj, a dependency-free Python helper that makes tls map on HTTP exchanges predictable.

nokaj: compact http utility for tls map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m nokaj input.http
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
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--strict` | fail on the first problem instead of collecting all of them |

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- A 304 response carries no body, so validators matter.
- Redirects drop or keep the method depending on the status code.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. A 304 response carries no body, so validators matter. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
nokaj: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
nokaj: request 2: warn - a CORS preflight is only sent for non-simple methods or head
nokaj: request 3: fix - header names are case-insensitive but some proxies still man
nokaj: request 4: fix - a 304 response carries no body, so validators matter
nokaj: request 5: ok - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
