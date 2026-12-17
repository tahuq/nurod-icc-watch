# nurod-icc-watch

A tiny Python checker: icc watch for image metadata, readable in one sitting.

Icc watch checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about icc watch
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/nurod-icc-watch/releases) and [wiki](https://github.com/tahuq/nurod-icc-watch/wiki)

## Quick start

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

## The problem

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. That alone justifies a check. Add the fact that metadata can leak location and device details when images are shared.

## Setup

```sh
pip install git+https://github.com/tahuq/nurod-icc-watch
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Resizing tools often drop metadata silently.
- XMP and IPTC can hold conflicting values for the same field.
- EXIF date-times have no time zone unless the offset tags are present.
- EXIF orientation means stored pixels may be rotated relative to display.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N tags |
| `--from-stdin` | take input on standard input |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

GPS coordinates in EXIF are rationals in degrees, minutes and seconds. Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. XMP and IPTC can hold conflicting values for the same field. EXIF date-times have no time zone unless the offset tags are present. EXIF orientation means stored pixels may be rotated relative to display.

## Example run

```
[OK] nurod-icc-watch tag=1 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] nurod-icc-watch tag=2 metadata can leak location and device details when images ar
[OK] nurod-icc-watch tag=3 resizing tools often drop metadata silently
[WARN] nurod-icc-watch tag=4 XMP and IPTC can hold conflicting values for the same field
[OK] nurod-icc-watch tag=5 EXIF date-times have no time zone unless the offset tags are
[OK] nurod-icc-watch tag=6 EXIF orientation means stored pixels may be rotated relative
[OK] nurod-icc-watch tag=7 GPS coordinates in EXIF are rationals in degrees, minutes an
[FIXABLE] nurod-icc-watch tag=8 metadata can leak location and device details when images ar
[WARN] nurod-icc-watch tag=9 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Unclear input is flagged rather than interpreted. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.
