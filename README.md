# xidas-fallback-fix

xidas-fallback-fix validates locale identifiers for fallback fix and reports problems in a stable, sortable format.

Fallback fix checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about fallback fix
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/xidas-fallback-fix/releases) and [wiki](https://github.com/tahuq/xidas-fallback-fix/wiki)

## The problem

Edge cases drive this project. Example one: sorting order depends on locale, not on code point order. Example two: BCP 47 tags use hyphens while POSIX locales use underscores.

## Quick start

```sh
python -m xidas-fallback-fix sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Plural rules vary: some languages have six plural forms.
- Number formatting swaps comma and period between locales.
- Fallback chains decide what a user sees when a translation is missing.

## Setup

```sh
pip install git+https://github.com/tahuq/xidas-fallback-fix
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Plural rules vary: some languages have six plural forms. Number formatting swaps comma and period between locales. Fallback chains decide what a user sees when a translation is missing. Script subtags like zh-Hant matter more than region for Chinese.

## Example run

```
[WARN] xidas-fallback-fix locale=1 sorting order depends on locale, not on code point order
[FIXABLE] xidas-fallback-fix locale=2 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] xidas-fallback-fix locale=3 plural rules vary: some languages have six plural forms
[OK] xidas-fallback-fix locale=4 number formatting swaps comma and period between locales
[FIXABLE] xidas-fallback-fix locale=5 fallback chains decide what a user sees when a translation i
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
