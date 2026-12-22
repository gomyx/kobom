# rerab: statistics CLI for measured quantities

rerab is a small TypeScript statistics CLI for measured quantities: it reads each quantity, reports what it finds, and exits with a clear status code.

## Why

The tool exists because kB means 1000 bytes and KiB means 1024, and tools mix them freely. A related trap is that floating-point rounding makes repeated unit conversion drift.

## Install

```sh
npm install github:gomyx/kobom  # then import from ./rerab
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx rerab sample.txt
npx rerab --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fix", "sample.txt"]);
```

## Options

| Option | Effect |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--fail-on warn|error` | choose which severity fails the run |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--json` | print findings as one JSON object per line |
| `--max N` | stop after N findings |
| `--quiet` | print nothing and only set the exit code |
| `--exclude GLOB` | skip paths matching GLOB |

## Edge cases it handles

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.

## Example report

```
rerab: sample.txt:272: error - kB means 1000 bytes and KiB means 1024, and tools mix them freely
rerab: sample.txt:28: ok - floating-point rounding makes repeated unit conversion drift
rerab: sample.txt:133: ok - the abbreviation m can mean metre or minute depending on con
rerab: sample.txt:120: error - Fahrenheit-Celsius conversion has an o
rerab: 4 quantitys checked, 3 need attention
```

## Exit codes

- 0: every quantity passed
- 2: at least one finding was reported
- 3: the input could not be read

## FAQ

**Which versions are supported?**
Node 20 or newer; nothing else is required.

**How do I silence one finding?**
Add it to a baseline file and pass `--baseline`; the rest of the report is unchanged.

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.


## Limitations

Locale-specific formats are detected but not converted.

## Configuration

```toml
[rerab]
strict = true
fail_on_warn = false
max_findings = false
```

Every key mirrors a command-line option; options on the command line win.

## Output format

Each finding is one line: the tool name, `path:line`, a status (fix, ok, error, warn) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.3.0: added a baseline file.
- 0.1.0: initial version.

## Design choices

Findings are sorted so output is stable. There is no plugin system; one file does one job. Errors go to stderr and findings to stdout.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. A failing fixture prints a diff of expected and actual output.

## Notes

US customary and imperial gallons differ by about 20 percent, so rerab treats that case explicitly. Dimensionless ratios still need a stated base to compare; the report says which rule fired.

## Common mistakes

- US customary and imperial gallons differ by about 20 percent; rerab flags it as `fix`.

## When not to use it

If your measured quantities come from one trusted generator and never change by hand, a schema test in that generator is simpler.
