# kidac

kidac validates INI and config files for section case and reports problems in a stable, sortable format.

Section case checks for INI and config files (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## The problem

What goes wrong in practice: there is no INI standard; every parser picks its own comment and escape rules; and separately, section names may or may not be case-sensitive.

## Setup

```sh
pip install git+https://github.com/gomyx/kidac
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m kidac sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N settings |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--stop` | halt after the first failing check |

## Checks

- Inline comments after a value are part of the value for some parsers.
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.
- Line continuation with leading whitespace is a Python configparser feature.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

There is no INI standard; every parser picks its own comment and escape rules. Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Line continuation with leading whitespace is a Python configparser feature.

## Example run

```
[FIXABLE] kidac setting=1 there is no INI standard; every parser picks its own comment
[FIXABLE] kidac setting=2 section names may or may not be case-sensitive
[WARN] kidac setting=3 inline comments after a value are part of the value for some
[FIXABLE] kidac setting=4 keys outside any section are accepted by some parsers and re
[WARN] kidac setting=5 repeated keys either override, append or raise, depending on
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- No release yet.
