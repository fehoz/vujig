# qosac

qosac checks text strings for hyphen score problems and prints a short, stable report you can diff in CI.

qosac: compact text utility for hyphen score (python)

## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Usage

```sh
python -m qosac input.txt
```

Or from code:

```python
from main import run

status = run(["--fix", "data.text"])
print(status)
```

Exit status is 0 when every string passes, 1 when something needs attention, 2 on bad input.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: case folding is not the same as lowercasing for some scripts, and the longest common subsequence is quadratic in time without pruning.

## Install

```sh
pip install git+https://github.com/fehoz/vujig
```

No runtime dependencies. Tested with Python 3.10+.

## Edge cases it handles

- Grapheme clusters, not code points, are what users see as characters.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons.
- Whitespace includes more than space and tab in Unicode.
- A similarity ratio needs a stated denominator to be comparable.
