# gagaj

This repository holds gagaj, a dependency-free Python helper that makes page map on SQL statements predictable.

gagaj: compact sql utility for page map (python)


## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/vujig
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m gagaj input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

The tool exists because string literals may contain semicolons. A related trap is that a trailing semicolon is optional in some clients and required in others.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- Keywords are case-insensitive but identifiers may not be.
- NULL comparisons need IS NULL, not =.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

String literals may contain semicolons. A trailing semicolon is optional in some clients and required in others. Comments can hide parts of a statement from naive splitters. Identifier quoting differs between dialects (double quotes, backticks, brackets). Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =.

## Example report

```
gagaj: statement 1: ok - string literals may contain semicolons
gagaj: statement 2: warn - a trailing semicolon is optional in some clients and require
gagaj: statement 3: fix - comments can hide parts of a statement from naive splitters
gagaj: statement 4: warn - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.

## Scope

gagaj only handles page map for SQL statements. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
