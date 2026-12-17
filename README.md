# jafan

Lint-style date fix checks for locale identifiers, implemented in Python with zero dependencies.

Date fix checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about date fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jafan/releases) and [wiki](https://github.com/tahuq/jafan/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/jafan
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m jafan sample.locale
```

From code:

```python
from main import run

code = run(["--json", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |
| `--from-stdin` | take input on standard input |

## The problem

Number formatting swaps comma and period between locales. That alone justifies a check. Add the fact that sorting order depends on locale, not on code point order.

## Checks

- Script subtags like zh-Hant matter more than region for Chinese.
- Plural rules vary: some languages have six plural forms.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Number formatting swaps comma and period between locales. Sorting order depends on locale, not on code point order. Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. Fallback chains decide what a user sees when a translation is missing. BCP 47 tags use hyphens while POSIX locales use underscores.

## Example run

```
[OK] jafan locale=1 number formatting swaps comma and period between locales
[FIXABLE] jafan locale=2 sorting order depends on locale, not on code point order
[OK] jafan locale=3 script subtags like zh-Hant matter more than region for Chin
[OK] jafan locale=4 plural rules vary: some languages have six plural forms
[FIXABLE] jafan locale=5 fallback chains decide what a user sees when a translation i
[FIXABLE] jafan locale=6 BCP 47 tags use hyphens while POSIX locales use underscores
[OK] jafan locale=7 number formatting swaps comma and period between locales
[FIXABLE] jafan locale=8 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
