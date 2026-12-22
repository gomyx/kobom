# pehif: formatter for calendar files

pehif is a small TypeScript formatter for calendar files: it reads each event, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx pehif sample.txt
npx pehif --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--sort", "sample.txt"]);
```

## Why

Two details cause most bugs here. First, UID collisions make clients merge unrelated events. Second, all-day events use DATE values, not midnight date-times.

## Install

```sh
npm install github:gomyx/kobom  # then import from ./pehif
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--sort` | sort findings by location before printing |
| `--exclude GLOB` | skip paths matching GLOB |
| `--jobs N` | check N files in parallel |
| `--json` | print findings as one JSON object per line |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--color auto|always|never` | control colored output |

## Example report

```
pehif: sample.txt:86: error - UID collisions make clients merge u
pehif: sample.txt:320: error - all-day events use DATE values, not midnight date-
pehif: sample.txt:248: error - lines longer than 75 octets must be folded
pehif: sample.txt:400: fix - recurrence rules with time zones expand differently acro
pehif: sample.txt:78: warn - exceptions to a recurrence are stored as separat
pehif: sample.txt:45: ok - VTIMEZONE blocks can disagree with
pehif: sample.txt:376: warn - UID collisions make clients merge unrelat
pehif: 7 events checked, 7 need attention
```

## Edge cases it handles

- Lines longer than 75 octets must be folded.
- Recurrence rules with time zones expand differently across DST changes.

## Exit codes

- 0: every event passed
- 1: at least one finding was reported
- 2: the input could not be read

## Configuration

```toml
[pehif]
max_findings = false
jobs = false
strict = 408
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.

**What about very large inputs?**
It streams one event at a time where the format allows, so memory stays roughly flat.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Does it change my calendar files?**
Only with `--fix`, and even then it writes a new file next to the input.


## Limitations

Very old dialects are read but flagged rather than silently accepted.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Add a fixture for every bug you fix.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, error, ok, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.2.0: added `--json` output.
- 0.1.0: initial version.

## Design choices

The parser never guesses silently; it reports ambiguity. Line and column numbers are 1-based, like most editors. Errors go to stderr and findings to stdout.

## Notes

VTIMEZONE blocks can disagree with the current IANA rules, so pehif treats that case explicitly. Exceptions to a recurrence are stored as separate RECURRENCE-ID events; the report says which rule fired.

## Common mistakes

- Exceptions to a recurrence are stored as separate RECURRENCE-ID events; pehif flags it as `ok`.
- VTIMEZONE blocks can disagree with the current IANA rules; pehif flags it as `ok`.

## When not to use it

If you need to rewrite calendar files in bulk, use a full parser library; pehif only reports and makes small, safe fixes.
