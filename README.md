# xorad

xorad grew out of a script I kept copying between projects to handle csp watch in HTTP exchanges.

xorad: compact http utility for csp watch (python)


## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/vujig
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m xorad input.http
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
| `--fix` | write a corrected copy next to the input |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because a 304 response carries no body, so validators matter. A related trap is that header names are case-insensitive but some proxies still mangle them.

## Edge cases it handles

- Access-Control-Allow-Origin cannot be '*' when credentials are included.
- Redirects drop or keep the method depending on the status code.
- A CORS preflight is only sent for non-simple methods or headers.
- Vary: Origin is needed when the allowed origin depends on the request.

## FAQ

**Does it change my HTTP exchanges?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**What about very large inputs?**
It streams requests where the format allows, so memory stays roughly flat.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

A 304 response carries no body, so validators matter. Header names are case-insensitive but some proxies still mangle them. Access-Control-Allow-Origin cannot be '*' when credentials are included. Redirects drop or keep the method depending on the status code. A CORS preflight is only sent for non-simple methods or headers. Vary: Origin is needed when the allowed origin depends on the request.

## Example report

```
xorad: request 1: warn - a 304 response carries no body, so validators matter
xorad: request 2: fix - header names are case-insensitive but some proxies still man
xorad: request 3: warn - Access-Control-Allow-Origin cannot be '*' when credentials a
xorad: request 4: fix - redirects drop or keep the method depending on the status co
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

xorad only handles csp watch for HTTP exchanges. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
