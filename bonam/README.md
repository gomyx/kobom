# bonam: HTTP consistency checker

bonam is a small Python consistency checker for HTTP exchanges: it reads each request, reports what it finds, and exits with a clear status code.

## Why

The tool exists because a 304 response carries no body, so validators matter. A related trap is that a CORS preflight is only sent for non-simple methods or headers.

## Usage

```sh
python -m bonam sample.txt
python -m bonam --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--color", "sample.txt"])
raise SystemExit(code)
```

## Example report

```
bonam: sample.txt:151: warn - a 304 response carries no body, so va
bonam: sample.txt:292: warn - a CORS preflight is only sent for non-sim
bonam: sample.txt:67: ok - redirects drop or keep the method depending on
bonam: sample.txt:296: ok - header names are case-insensitive but some
bonam: sample.txt:32: fix - Access-Control-Allow-Origin cannot be '*' when c
bonam: sample.txt:323: error - Vary: Origin is needed when the allowed origin depends o
bonam: sample.txt:203: warn - a 304 response carries no body, so validators matter
bonam: 7 requests checked, 6 need attention
```

## Edge cases it handles

- Redirects drop or keep the method depending on the status code.
- Header names are case-insensitive but some proxies still mangle them.

## Install

```sh
pip install "git+https://github.com/gomyx/kobom#subdirectory=bonam"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Options

| Option | Effect |
|---|---|
| `--color auto|always|never` | control colored output |
| `--max N` | stop after N findings |
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing and only set the exit code |
| `--fail-on warn|error` | choose which severity fails the run |

## Configuration

```toml
[bonam]
fail_on_warn = true
max_findings = true
baseline_enabled = false
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every request passed
- 1: at least one finding was reported
- 4: the input could not be read

## Limitations

It does not try to repair every malformed request; it reports what it cannot handle and moves on.

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. bonam is for scripts and CI jobs where one small file is easier to audit.

**What about very large inputs?**
It streams one request at a time where the format allows, so memory stays roughly flat.


## Output format

Each finding is one line: the tool name, `path:line`, a status (error, ok, fix, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Notes

Vary: Origin is needed when the allowed origin depends on the request, so bonam treats that case explicitly. Access-Control-Allow-Origin cannot be '*' when credentials are included; the report says which rule fired.

## Design choices

Line and column numbers are 1-based, like most editors. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Changelog

- 0.2.0: added a baseline file.
- 0.1.0: initial version.

## Common mistakes

- Access-Control-Allow-Origin cannot be '*' when credentials are included; bonam flags it as `ok`.
- Vary: Origin is needed when the allowed origin depends on the request; bonam flags it as `fix`.

## When not to use it

If your HTTP exchanges come from one trusted generator and never change by hand, a schema test in that generator is simpler.
