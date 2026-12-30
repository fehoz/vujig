# telam

telam grew out of a script I kept copying between projects to handle field map in log files.

telam: compact log utility for field map (python)


## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/vujig
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m telam input.log
```

Or from code:

```python
from main import run

status = run(["--report", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N lines |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Why

Two details cause most bugs here. First, time zones are often implied rather than written. Second, trace IDs may be hex, UUIDs or base64 depending on the tracer.

## Edge cases it handles

- Timestamps come in several formats in the same file once services are mixed.
- Log rotation can split one event across two files.
- Multi-line stack traces break line-oriented tools.

## FAQ

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Does it change my log files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Time zones are often implied rather than written. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Timestamps come in several formats in the same file once services are mixed. Log rotation can split one event across two files. Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly.

## Example report

```
telam: line 1: warn - time zones are often implied rather than written
telam: line 2: warn - trace IDs may be hex, UUIDs or base64 depending on the trace
telam: line 3: fix - timestamps come in several formats in the same file once ser
telam: line 4: ok - log rotation can split one event across two files
telam: line 5: warn - multi-line stack traces break line-oriented tools
telam: line 6: ok - ANSI colour codes end up in files when a TTY is detected wro
telam: line 7: warn - time zones are often implied rather than written
telam: line 8: ok - trace IDs may be hex, UUIDs or base64 depending on the trace
telam: line 9: ok - timestamps come in several formats in the same file once ser
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
