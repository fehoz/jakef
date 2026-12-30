# qosah

qosah checks HTTP exchanges for gzip map problems and prints a short, stable report you can diff in CI.

qosah: compact http utility for gzip map (python)


## Links

- [Releases](https://github.com/fehoz/jakef/releases) and [wiki](https://github.com/fehoz/jakef/wiki)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Access-Control-Allow-Origin cannot be '*' when credentials are included, and redirects drop or keep the method depending on the status code.

## Usage

```sh
python -m qosah input.http
```

Or from code:

```python
from main import run

status = run(["--strict", "data.http"])
print(status)
```

Exit status is 0 when every request passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Vary: Origin is needed when the allowed origin depends on the request.
- A 304 response carries no body, so validators matter.
- Header names are case-insensitive but some proxies still mangle them.
- A CORS preflight is only sent for non-simple methods or headers.

## Install

```sh
pip install git+https://github.com/fehoz/jakef
```

No runtime dependencies. Tested with Python 3.10+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |
| `--fix` | write a corrected copy next to the input |
| `--max N` | stop after N requests |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. Vary: Origin is needed when the allowed origin depends on the request. A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. A CORS preflight is only sent for non-simple methods or headers.

## Example report

```
qosah: request 1: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
qosah: request 2: warn - redirects drop or keep the method depending on the status co
qosah: request 3: fix - Vary: Origin is needed when the allowed origin depends on th
qosah: request 4: ok - a 304 response carries no body, so validators matter
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.

## Scope

qosah only handles gzip map for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
