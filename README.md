# gitec

gitec checks HTTP exchanges for vary guard problems and prints a short, stable report you can diff in CI.

gitec: compact http utility for vary guard (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Usage

```sh
python -m gitec input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, Access-Control-Allow-Origin cannot be '*' when credentials are included. Second, a CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Header names are case-insensitive but some proxies still mangle them.
- Redirects drop or keep the method depending on the status code.
- A 304 response carries no body, so validators matter.
- Vary: Origin is needed when the allowed origin depends on the request.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N requests |
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. A CORS preflight is only sent for non-simple methods or headers. Header names are case-insensitive but some proxies still mangle them. Redirects drop or keep the method depending on the status code. A 304 response carries no body, so validators matter. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
gitec: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
gitec: request 2: ok - a CORS preflight is only sent for non-simple methods or head
gitec: request 3: ok - header names are case-insensitive but some proxies still man
gitec: request 4: fix - redirects drop or keep the method depending on the status co
gitec: request 5: ok - a 304 response carries no body, so validators matter
gitec: request 6: warn - Vary: Origin is needed when the allowed origin depends on th
gitec: request 7: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. There is no configuration file, only flags. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: first release.
