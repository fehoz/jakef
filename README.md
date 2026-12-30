# niwom

This repository holds niwom, a dependency-free Python helper that makes mime scan on HTTP exchanges predictable.

niwom: compact http utility for mime scan (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Vary: Origin is needed when the allowed origin depends on the request, and a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m niwom input.http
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- A 304 response carries no body, so validators matter.
- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Header names are case-insensitive but some proxies still mangle them.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Vary: Origin is needed when the allowed origin depends on the request. A CORS preflight is only sent for non-simple methods or headers. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Access-Control-Allow-Origin cannot be '*' when credentials are included. Header names are case-insensitive but some proxies still mangle them.

## Example report

```
niwom: request 1: warn - Vary: Origin is needed when the allowed origin depends on th
niwom: request 2: ok - a CORS preflight is only sent for non-simple methods or head
niwom: request 3: fix - redirects drop or keep the method depending on the status co
niwom: request 4: ok - a 304 response carries no body, so validators matter
niwom: request 5: fix - Access-Control-Allow-Origin cannot be '*' when credentials a
niwom: request 6: fix - header names are case-insensitive but some proxies still man
niwom: request 7: ok - Vary: Origin is needed when the allowed origin depends on th
niwom: request 8: fix - a CORS preflight is only sent for non-simple methods or head
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
