# notov: statistics CLI for measured quantities

notov is a small TypeScript statistics CLI for measured quantities: it reads each quantity, reports what it finds, and exits with a clear status code.

## Why

In practice two things go wrong: dimensionless ratios still need a stated base to compare, and Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. notov reports both instead of guessing.

## Usage

```sh
npx notov sample.txt
npx notov --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--baseline", "sample.txt"]);
```

## Example report

```
notov: sample.txt:101: ok - dimensionless ratios still need a stated base to
notov: sample.txt:307: error - Fahrenheit-Celsius conversion has an
notov: sample.txt:202: ok - kB means 1000 bytes and KiB means 1024, and tools mix them freely
notov: sample.txt:347: fix - floating-point rounding makes repeate
notov: 4 quantitys checked, 1 need attention
```

## Edge cases it handles

- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

## Install

```sh
npm install github:gomyx/kobom  # then import from ./notov
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--baseline FILE` | ignore findings already listed in FILE |
| `--exclude GLOB` | skip paths matching GLOB |
| `--quiet` | print nothing and only set the exit code |
| `--summary` | print only the totals line |
| `--stdin` | read from standard input |
| `--fail-on warn|error` | choose which severity fails the run |
| `--sort` | sort findings by location before printing |

## Configuration

```toml
[notov]
baseline_enabled = false
sort = 90
max_findings = false
```

Every key mirrors a command-line option; options on the command line win.

## Exit codes

- 0: every quantity passed
- 1: at least one finding was reported
- 3: the input could not be read

## Limitations

Very old dialects are read but flagged rather than silently accepted.

## FAQ

**Which versions are supported?**
Node 20 or newer; nothing else is required.

**What about very large inputs?**
It streams one quantity at a time where the format allows, so memory stays roughly flat.


## Design choices

The parser never guesses silently; it reports ambiguity. Line and column numbers are 1-based, like most editors. Errors go to stderr and findings to stdout.

## Testing

Fixtures are tiny on purpose: one quantity per file, named after the problem it shows. A failing fixture prints a diff of expected and actual output.

## Changelog

- 0.3.0: added `--json` output.
- 0.1.0: initial version.

## Notes

US customary and imperial gallons differ by about 20 percent, so notov treats that case explicitly. The abbreviation m can mean metre or minute depending on context; the report says which rule fired.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, warn, fix, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- US customary and imperial gallons differ by about 20 percent; notov flags it as `fix`.

## When not to use it

For one-off checks an editor plugin may be faster; notov is built for scripts and CI.
