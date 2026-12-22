# kifuf: DNS statistics CLI

kifuf is a small TypeScript statistics CLI for DNS records: it reads each record, reports what it finds, and exits with a clear status code.

## Usage

```sh
npx kifuf sample.txt
npx kifuf --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--exclude", "sample.txt"]);
```

## Why

The tool exists because trailing dots make a name absolute; without one it may be completed with a search domain. A related trap is that TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Install

```sh
npm install github:gomyx/kobom  # then import from ./kifuf
```

No runtime dependencies. Needs Node 20 or newer.

## Options

| Option | Effect |
|---|---|
| `--exclude GLOB` | skip paths matching GLOB |
| `--json` | print findings as one JSON object per line |
| `--stdin` | read from standard input |
| `--fix` | write a corrected copy next to the input |
| `--fail-on warn|error` | choose which severity fails the run |
| `--color auto|always|never` | control colored output |
| `--summary` | print only the totals line |

## Example report

```
kifuf: sample.txt:12: error - trailing dots make a name absolute; without one it may be com
kifuf: sample.txt:369: error - TTLs are cached by resolvers, so lowering one takes effect
kifuf: sample.txt:7: ok - TXT records longer than 255 bytes are split into several str
kifuf: sample.txt:129: ok - SPF allows at most 10 DNS lookups during evaluation
kifuf: sample.txt:399: ok - wildcard records do not match names that exist with other ty
kifuf: 5 records checked, 5 need attention
```

## Edge cases it handles

- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.

## Exit codes

- 0: every record passed
- 1: at least one finding was reported
- 3: the input could not be read

## Configuration

```toml
[kifuf]
strict = 91
sort = true
jobs = true
```

Every key mirrors a command-line option; options on the command line win.

## FAQ

**Does it need network access?**
No. It reads local files or standard input and never opens a connection.

**Why not use a bigger library?**
If you already depend on one, use it. kifuf is for scripts and CI jobs where one small file is easier to audit.

**Does it change my DNS records?**
Only with `--fix`, and even then it writes a new file next to the input.

**Which versions are supported?**
Node 20 or newer; nothing else is required.


## Limitations

It does not try to repair every malformed record; it reports what it cannot handle and moves on.

## Changelog

- 0.1.0: added `--json` output.
- 0.1.0: initial version.

## Notes

A CNAME cannot coexist with other records at the same name, so kifuf treats that case explicitly. Wildcard records do not match names that exist with other types; the report says which rule fired.

## Testing

Fixtures are tiny on purpose: one record per file, named after the problem it shows. Add a fixture for every bug you fix.

## Output format

Each finding is one line: the tool name, `path:line`, a status (warn, ok, fix, error) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Design choices

Findings are sorted so output is stable. Paths in the report are relative to the working directory. Line and column numbers are 1-based, like most editors.

## Common mistakes

- A CNAME cannot coexist with other records at the same name; kifuf flags it as `ok`.

## When not to use it

For one-off checks an editor plugin may be faster; kifuf is built for scripts and CI.
