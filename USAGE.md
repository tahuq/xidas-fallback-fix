# Using xidas-fallback-fix

This usage guide shows how to run xidas-fallback-fix on locale identifiers, from a one-off fallback fix check to a step in a CI job.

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

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N locales |
