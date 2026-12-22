# sobum: DNS consistency checker

sobum is a small TypeScript consistency checker for DNS records: it reads each record, reports what it finds, and exits with a clear status code.

## Why

The tool exists because TXT records longer than 255 bytes are split into several strings. A related trap is that wildcard records do not match names that exist with other types.

## Install

```sh
npm install github:gomyx/kobom  # then import from ./sobum
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx sobum sample.txt
npx sobum --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-on", "sample.txt"]);
```

## Options

| Option | Effect |
|---|---|
| `--fail-on warn|error` | choose which severity fails the run |
| `--exclude GLOB` | skip paths matching GLOB |
| `--fix` | write a corrected copy next to the input |
| `--summary` | print only the totals line |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--max N` | stop after N findings |

## Edge cases it handles

- SPF allows at most 10 DNS lookups during evaluation.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- A CNAME cannot coexist with other records at the same name.

## Example report

```
sobum: sample.txt:388: ok - TXT records longer than 255 bytes are
sobum: sample.txt:97: ok - wildcard records do not match names th
sobum: sample.txt:118: warn - SPF allows at most 10 DNS lookups during evaluation
sobum: sample.txt:125: error - TTLs are cached by resolvers, so lowering one takes effect only after
sobum: sample.txt:20: error - a CNAME cannot coexist with other records
sobum: 5 records checked, 4 need attention
```

## Exit codes

- 0: every record passed
- 1: at least one finding was reported
- 2: the input could not be read

## FAQ

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**What about very large inputs?**
It streams one record at a time where the format allows, so memory stays roughly flat.


## Limitations

It does not try to repair every malformed record; it reports what it cannot handle and moves on.

## Configuration

```toml
[sobum]
sort = false
jobs = 431
strict = 34
```

Every key mirrors a command-line option; options on the command line win.

## Notes

Trailing dots make a name absolute; without one it may be completed with a search domain, so sobum treats that case explicitly. A CNAME cannot coexist with other records at the same name; the report says which rule fired.

## Testing

Each edge case above has a fixture under `tests/` and a stored expected report; the suite compares them byte for byte. Run them with `npm test`.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, fix, warn, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Errors go to stderr and findings to stdout. Line and column numbers are 1-based, like most editors. Defaults are strict; flags relax them.

## Changelog

- 0.4.0: first public version.
- 0.1.0: initial version.

## Common mistakes

- Trailing dots make a name absolute; without one it may be completed with a search domain; sobum flags it as `ok`.

## When not to use it

If your DNS records come from one trusted generator and never change by hand, a schema test in that generator is simpler.
