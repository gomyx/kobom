# dusus: Git pretty-printer

dusus is a small Python pretty-printer for Git repositories: it reads each ref, reports what it finds, and exits with a clear status code.

## Why

In practice two things go wrong: shallow clones hide history that age checks depend on, and tags can be lightweight or annotated, with different metadata. dusus reports both instead of guessing.

## Install

```sh
pip install "git+https://github.com/gomyx/kobom#subdirectory=dusus"
```

No runtime dependencies. Needs Python 3.10 or newer.

## Usage

```sh
python -m dusus sample.txt
python -m dusus --json sample.txt > report.jsonl
```

From code:

```python
from main import run

code = run(["--strict", "sample.txt"])
raise SystemExit(code)
```

## Options

| Option | Effect |
|---|---|
| `--strict` | stop at the first problem instead of collecting all of them |
| `--color auto|always|never` | control colored output |
| `--jobs N` | check N files in parallel |
| `--quiet` | print nothing and only set the exit code |
| `--exclude GLOB` | skip paths matching GLOB |
| `--stdin` | read from standard input |

## Edge cases it handles

- Default branch names vary between main, master and others.
- Branch names can contain slashes, which look like paths.
- Commit dates and author dates differ after a rebase.

## Example report

```
dusus: sample.txt:387: ok - shallow clones hide history that age checks depend on
dusus: sample.txt:136: fix - tags can be lightweight or annotated,
dusus: sample.txt:120: warn - default branch names vary between main, maste
dusus: sample.txt:374: error - branch names can contain slashes, which look like paths
dusus: 4 refs checked, 3 need attention
```

## Exit codes

- 0: every ref passed
- 1: at least one finding was reported
- 2: the input could not be read

## FAQ

**What about very large inputs?**
It streams one ref at a time where the format allows, so memory stays roughly flat.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.


## Limitations

Locale-specific formats are detected but not converted.

## Configuration

```toml
[dusus]
jobs = true
color = false
sort = 40
```

Every key mirrors a command-line option; options on the command line win.

## Design choices

Line and column numbers are 1-based, like most editors. The parser never guesses silently; it reports ambiguity. There is no plugin system; one file does one job.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `python -m pytest`.

## Changelog

- 0.4.0: added `--json` output.
- 0.1.0: initial version.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, fix, error, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Notes

Merged branches are not always deleted on the remote, so dusus treats that case explicitly. Commit dates and author dates differ after a rebase; the report says which rule fired.

## Common mistakes

- Merged branches are not always deleted on the remote; dusus flags it as `ok`.

## When not to use it

If your Git repositories come from one trusted generator and never change by hand, a schema test in that generator is simpler.
