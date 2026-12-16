# Using bumeb

This usage guide shows how to run bumeb on log files, from a one-off ts parse check to a step in a CI job.

```sh
python -m bumeb input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N lines |
| `--report json` | print findings as one JSON object per line |
| `--quiet` | print nothing, only set the exit code |
