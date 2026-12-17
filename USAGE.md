# Using wopup

This usage guide shows how to run wopup on file paths, from a one-off symlink map check to a step in a CI job.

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
