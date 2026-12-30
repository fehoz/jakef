# fuqev

This repository holds fuqev, a dependency-free Python helper that makes cookie lint on HTTP exchanges predictable.

fuqev: compact http utility for cookie lint (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

The tool exists because header names are case-insensitive but some proxies still mangle them. A related trap is that Access-Control-Allow-Origin cannot be '*' when credentials are included.

## Usage

```sh
python -m fuqev input.http
```

Or from code:

```python
from main import run

status = run(["--report", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- A 304 response carries no body, so validators matter.
- A CORS preflight is only sent for non-simple methods or headers.
- Redirects drop or keep the method depending on the status code.
- Vary: Origin is needed when the allowed origin depends on the request.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |
| `--quiet` | print nothing, only set the exit code |

## Limitations

Locale-specific formats are detected but not converted.

## Contributing

Small pull requests with a test case are welcome.

## Background

Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. A 304 response carries no body, so validators matter. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
fuqev: request 1: warn - header names are case-insensitive but some proxies still man
fuqev: request 2: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
fuqev: request 3: warn - a 304 response carries no body, so validators matter
fuqev: request 4: ok - a CORS preflight is only sent for non-simple methods or head
fuqev: request 5: fix - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

fuqev only handles cookie lint for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
