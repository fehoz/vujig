# tacej

tacej checks network identifiers for bogon fix problems and prints a short, stable report you can diff in CI.

tacej: compact net utility for bogon fix (python)

## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Usage

```sh
python -m tacej input.net
```

Or from code:

```python
from main import run

status = run(["--report", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, leading zeros in dotted IPv4 are octal to some libraries. Second, IPv6 addresses have several valid textual forms for the same value.

## Install

```sh
pip install git+https://github.com/fehoz/vujig
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Zone identifiers such as %eth0 are part of link-local IPv6 text.
- CIDR blocks with host bits set are accepted by some tools and rejected by others.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors).
- 4-byte ASNs can be written as plain integers or in asdot notation.
