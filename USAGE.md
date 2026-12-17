# Using nurod-icc-watch

This usage guide shows how to run nurod-icc-watch on image metadata, from a one-off icc watch check to a step in a CI job.

```sh
python -m nurod-icc-watch sample.exif
```

From code:

```python
from main import run

code = run(["--json", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |
