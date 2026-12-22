# kobom: a toolbox of 10 small command-line checkers

kobom is a collection of 10 small, dependency-free command-line tools for structured text: linters, validators and formatters for formats such as CSV, DNS, Git, HTTP, TLS, calendar files. Each tool lives in its own folder or doc page and can be used on its own.

## Tools

- [kifuf](kifuf/README.md): DNS statistics CLI
- [bufeb](docs/bufeb.md): TLS validator
- [bonam](bonam/README.md): HTTP consistency checker
- [bipus](docs/bipus.md): CSV linter
- [notov](notov/README.md): measured quantities statistics CLI
- [pepin](docs/pepin.md): environment files encoding checker
- [sobum](sobum/README.md): DNS consistency checker
- [dusus](docs/dusus.md): Git pretty-printer
- [pehif](pehif/README.md): calendar files formatter
- [rerab](docs/rerab.md): measured quantities statistics CLI

## Conventions shared by every tool

- Findings go to stdout, one per line, as `tool: path:line: status - reason`.
- Errors go to stderr.
- Exit status 0 means nothing was found, 1 means findings were reported, and a higher number means the input could not be read.
- `--json` prints one JSON object per finding.
- Nothing is rewritten unless `--fix` is passed, and then a new file is written next to the input.

## Quick start

```sh
# DNS statistics CLI
kifuf --json input  # kifuf is a small TypeScript statistics CLI for DNS records
# TLS validator
bufeb --json input  # bufeb is a small Python validator for TLS certificates
# HTTP consistency checker
bonam --json input  # bonam is a small Python consistency checker for HTTP exchang
# CSV linter
bipus --json input  # bipus is a small Python linter for CSV files
# measured quantities statistics CLI
notov --json input  # notov is a small TypeScript statistics CLI for measured quan
# environment files encoding checker
pepin --json input  # pepin is a small TypeScript encoding checker for environment
# DNS consistency checker
sobum --json input  # sobum is a small TypeScript consistency checker for DNS reco
# Git pretty-printer
dusus --json input  # dusus is a small Python pretty-printer for Git repositories
# calendar files formatter
pehif --json input  # pehif is a small TypeScript formatter for calendar files
# measured quantities statistics CLI
rerab --json input  # rerab is a small TypeScript statistics CLI for measured quan
```

## Why one toolbox

Small checks are easier to trust than one large framework: each tool here reads one kind of input, reports what it finds, and stops. Keeping them together means they share one output format, one set of exit codes and one test harness, so a CI job can run several of them and read the results the same way.

## Layout

Some tools have a folder with their own README; others are documented as a single page under `docs/`. The code for each tool is one file, so it can be copied into another project without the rest of the toolbox.

## Contributing

Open an issue with the smallest input that shows the problem and the output you expected. New tools are welcome if they do one job and need no dependencies.
