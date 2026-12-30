# xiwuj

xiwuj checks environment files for unused score problems and prints a short, stable report you can diff in CI.

xiwuj: compact env utility for unused score (typescript)


## Links

- [Releases](https://github.com/tahuq/qelal/releases) and [wiki](https://github.com/tahuq/qelal/wiki)

## Install

```sh
npm install github:tahuq/qelal
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx xiwuj input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N variables |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |

## Why

The tool exists because .env files have no single standard for quoting or escaping. A related trap is that multi-line values need quotes and are often mishandled.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Duplicate keys silently override earlier ones.
- Secrets end up in .env files that get committed.
- Export prefixes are accepted by some loaders and not others.

## FAQ

**Does it change my environment files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams variables where the format allows, so memory stays roughly flat.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

.env files have no single standard for quoting or escaping. Multi-line values need quotes and are often mishandled. Variable expansion like ${VAR} is loader-specific. Duplicate keys silently override earlier ones. Secrets end up in .env files that get committed. Export prefixes are accepted by some loaders and not others.

## Example report

```
xiwuj: variable 1: ok - .env files have no single standard for quoting or escaping
xiwuj: variable 2: fix - multi-line values need quotes and are often mishandled
xiwuj: variable 3: fix - variable expansion like ${VAR} is loader-specific
xiwuj: variable 4: ok - duplicate keys silently override earlier ones
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
