# bufeb: TLS validator

bufeb is a small Python validator for TLS certificates: it reads each certificate, reports what it finds, and exits with a clear status code.

## Usage

```sh
python -m bufeb sample.txt
python -m bufeb --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--jobs", "sample.txt"])
raise SystemExit(code)
```

## Why

Wildcards cover exactly one label, not sub-subdomains. That alone breaks more pipelines than people expect, and on top of it public certificate lifetimes are capped and keep getting shorter.

## Install

```sh
pip install "git+https://github.com/gomyx/kobom#subdirectory=bufeb"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--jobs N` | check N files in parallel |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--color auto|always|never` | control colored output |
| `--exclude GLOB` | skip paths matching GLOB |
| `--json` | print findings as one JSON object per line |
| `--sort` | sort findings by location before printing |
| `--max N` | stop after N findings |

## Example report

```
bufeb: sample.txt:87: ok - wildcards cover exactly one label, not sub-subdomains
bufeb: sample.txt:188: fix - public certificate lifetimes are capped and keep getting shorter
bufeb: sample.txt:397: fix - intermediate certificates must be sent by the server; c
bufeb: sample.txt:49: fix - clock skew on a client makes a fresh certificate look not-yet-valid
bufeb: sample.txt:339: fix - PEM bundles can hold certificates in any order, but servers expect
bufeb: 5 certificates checked, 5 need attention
```

## Edge cases it handles

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Exit codes

- 0: every certificate passed
- 1: at least one finding was reported
- 4: the input could not be read

## Configuration

```toml
[bufeb]
fail_on_warn = true
max_findings = 334
color = true
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**What about very large inputs?**
It streams one certificate at a time where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.


## Limitations

Locale-specific formats are detected but not converted.

## Notes

The subject CN is ignored by modern clients when a SAN extension is present, so bufeb treats that case explicitly. PEM bundles can hold certificates in any order, but servers expect leaf first; the report says which rule fired.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. A failing fixture prints a diff of expected and actual output.

## Design choices

Line and column numbers are 1-based, like most editors. Findings are sorted so output is stable. Errors go to stderr and findings to stdout.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, ok, error, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.2.0: added a baseline file.
- 0.1.0: initial version.

## Common mistakes

- The subject CN is ignored by modern clients when a SAN extension is present; bufeb flags it as `warn`.

## When not to use it

For one-off checks an editor plugin may be faster; bufeb is built for scripts and CI.
