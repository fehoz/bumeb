# bumeb

bumeb is a small Python tool for ts parse on log files: it reads input, reports what it finds, and exits with a clear status code.

bumeb: compact log utility for ts parse (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about ts parse
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/bumeb/releases) and [wiki](https://github.com/fehoz/bumeb/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/bumeb
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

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

## Why

Two details cause most bugs here. First, multi-line stack traces break line-oriented tools. Second, ANSI colour codes end up in files when a TTY is detected wrongly.

## Edge cases it handles

- Log rotation can split one event across two files.
- Timestamps come in several formats in the same file once services are mixed.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer.

## FAQ

**What about very large inputs?**
It streams lines where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Multi-line stack traces break line-oriented tools. ANSI colour codes end up in files when a TTY is detected wrongly. Log rotation can split one event across two files. Timestamps come in several formats in the same file once services are mixed. Trace IDs may be hex, UUIDs or base64 depending on the tracer. Time zones are often implied rather than written.

## Example report

```
bumeb: line 1: ok - multi-line stack traces break line-oriented tools
bumeb: line 2: fix - ANSI colour codes end up in files when a TTY is detected wro
bumeb: line 3: warn - log rotation can split one event across two files
bumeb: line 4: fix - timestamps come in several formats in the same file once ser
bumeb: line 5: fix - trace IDs may be hex, UUIDs or base64 depending on the trace
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
