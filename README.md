# wopup

wopup validates file paths for symlink map and reports problems in a stable, sortable format.

Symlink map checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about symlink map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/wopup/releases) and [wiki](https://github.com/tahuq/wopup/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/wopup
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m wopup sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N paths |
| `--apply` | write fixes to a new file |

## The problem

Edge cases drive this project. Example one: Windows accepts both slashes but some APIs only one. Example two: case-insensitive file systems make Readme.md and README.md collide.

## Checks

- Unicode file names may be stored in NFC or NFD depending on the OS.
- Path length limits differ between systems and APIs.
- Symlinks can make two different paths point to one file.
- Reserved names like CON and NUL cannot be files on Windows.

## Common questions

**Does it touch the original file paths?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest path that shows the problem.

## Reference

Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Unicode file names may be stored in NFC or NFD depending on the OS. Path length limits differ between systems and APIs. Symlinks can make two different paths point to one file. Reserved names like CON and NUL cannot be files on Windows.

## Example run

```
[WARN] wopup path=1 Windows accepts both slashes but some APIs only one
[FIXABLE] wopup path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] wopup path=3 Unicode file names may be stored in NFC or NFD depending on 
[OK] wopup path=4 path length limits differ between systems and APIs
[WARN] wopup path=5 symlinks can make two different paths point to one file
[FIXABLE] wopup path=6 reserved names like CON and NUL cannot be files on Windows
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.
