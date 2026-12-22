# pepin: encoding checker for environment files

pepin is a small TypeScript encoding checker for environment files: it reads each variable, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx pepin sample.txt
npx pepin --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stdin", "sample.txt"]);
```

## Why

Multi-line values need quotes and are often mishandled. That alone breaks more pipelines than people expect, and on top of it duplicate keys silently override earlier ones.

## Install

```sh
npm install github:gomyx/kobom  # then import from ./pepin
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--stdin` | read from standard input |
| `--exclude GLOB` | skip paths matching GLOB |
| `--summary` | print only the totals line |
| `--strict` | stop at the first problem instead of collecting all of them |

## Example report

```
pepin: sample.txt:256: ok - multi-line values need quotes and are often mishandled
pepin: sample.txt:192: ok - duplicate keys silently override earlier
pepin: sample.txt:128: fix - export prefixes are accepted by some loaders and not others
pepin: sample.txt:275: fix - secrets end up in .env files that get committed
pepin: sample.txt:178: warn - variable expansion like ${VAR} is loader
pepin: sample.txt:374: fix - .env files have no single standard for quotin
pepin: 6 variables checked, 3 need attention
```

## Edge cases it handles

- Export prefixes are accepted by some loaders and not others.
- Secrets end up in .env files that get committed.
- Variable expansion like ${VAR} is loader-specific.

## Exit codes

- 0: every variable passed
- 1: at least one finding was reported
- 3: the input could not be read

## Configuration

```toml
[pepin]
fail_on_warn = true
sort = true
color = false
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. pepin is for scripts and CI jobs where one small file is easier to audit.

**Can it run in CI?**
Yes. The exit code is the contract, and `--json` gives one machine-readable finding per line.


## Limitations

It checks structure, not meaning; a well-formed variable can still be wrong for your use.

## Notes

.env files have no single standard for quoting or escaping, so pepin treats that case explicitly. Variable expansion like ${VAR} is loader-specific; the report says which rule fired.

## Testing

Fixtures are tiny on purpose: one variable per file, named after the problem it shows. A failing fixture prints a diff of expected and actual output.

## Design choices

Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity. Paths in the report are relative to the working directory.

## Output format

Each finding is one line: the tool name, `path:line`, a status (error, warn, fix, ok) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Changelog

- 0.2.0: first public version.
- 0.1.0: initial version.

## Common mistakes

- .env files have no single standard for quoting or escaping; pepin flags it as `ok`.

## When not to use it

If you need to rewrite environment files in bulk, use a full parser library; pepin only reports and makes small, safe fixes.
