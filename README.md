# rajeh

rajeh is a small Python tool for lock wait scan on SQL statements: it reads input, reports what it finds, and exits with a clear status code.

rajeh: compact sql utility for lock wait scan (python)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about lock wait scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/rajeh/releases) and [wiki](https://github.com/fehoz/rajeh/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/rajeh
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rajeh input.sql
```

Or from code:

```python
from main import run

status = run(["--fix", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--max N` | stop after N statements |
| `--fix` | write a corrected copy next to the input |

## Why

Two details cause most bugs here. First, keywords are case-insensitive but identifiers may not be. Second, NULL comparisons need IS NULL, not =.

## Edge cases it handles

- Comments can hide parts of a statement from naive splitters.
- A trailing semicolon is optional in some clients and required in others.
- Identifier quoting differs between dialects (double quotes, backticks, brackets).
- String literals may contain semicolons.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Keywords are case-insensitive but identifiers may not be. NULL comparisons need IS NULL, not =. Comments can hide parts of a statement from naive splitters. A trailing semicolon is optional in some clients and required in others. Identifier quoting differs between dialects (double quotes, backticks, brackets). String literals may contain semicolons.

## Example report

```
rajeh: statement 1: fix - keywords are case-insensitive but identifiers may not be
rajeh: statement 2: warn - NULL comparisons need IS NULL, not =
rajeh: statement 3: ok - comments can hide parts of a statement from naive splitters
rajeh: statement 4: fix - a trailing semicolon is optional in some clients and require
rajeh: statement 5: fix - identifier quoting differs between dialects (double quotes, 
rajeh: statement 6: warn - string literals may contain semicolons
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Errors go to stderr and findings to stdout. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
