# bipus: CSV linter

bipus is a small Python linter for CSV files: it reads each row, reports what it finds, and exits with a clear status code.

## Install

```sh
pip install "git+https://github.com/gomyx/kobom#subdirectory=bipus"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m bipus sample.csv
python -m bipus --json sample.csv > report.jsonl
```

From code:

```python
from main import run

code = run(["--max", "sample.csv"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--max N` | stop after N findings |
| `--sort` | sort findings by location before printing |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--quiet` | print nothing and only set the exit code |
| `--jobs N` | check N files in parallel |

## Exit codes

- 0: every row passed
- 1: at least one finding was reported
- 3: the input could not be read

## Why

Numeric-looking IDs lose leading zeros when opened in spreadsheets. That alone breaks more pipelines than people expect, and on top of it RFC 4180 is followed loosely; quoted newlines inside fields are common.

## Edge cases it handles

- Header names often differ only in case, spaces or punctuation.
- Empty trailing columns change the field count per row.

## Example report

```
bipus: sample.csv:111: fix - numeric-looking IDs lose leading zeros when opened
bipus: sample.csv:221: ok - RFC 4180 is followed loosely; quoted newlines inside fields
bipus: sample.csv:220: warn - header names often differ only in case, spaces or punctuation
bipus: sample.csv:33: error - empty trailing columns change the field count p
bipus: sample.csv:221: fix - Excel adds a BOM and may use semicolons in some local
bipus: sample.csv:95: ok - mixed line endings appear when files are concatenated
bipus: 6 rows checked, 6 need attention
```

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. bipus is for scripts and CI jobs where one small file is easier to audit.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.


## Limitations

Very old dialects are read but flagged rather than silently accepted.

## Changelog

- 0.4.0: first public version.
- 0.1.0: initial version.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Notes

Mixed line endings appear when files are concatenated, so bipus treats that case explicitly. Excel adds a BOM and may use semicolons in some locales; the report says which rule fired.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, fix, warn, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. There is no plugin system; one file does one job.

## Common mistakes

- Excel adds a BOM and may use semicolons in some locales; bipus flags it as `ok`.
- Mixed line endings appear when files are concatenated; bipus flags it as `error`.

## When not to use it

For one-off checks an editor plugin may be faster; bipus is built for scripts and CI.
