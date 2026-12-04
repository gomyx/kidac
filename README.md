# kidac

kidac is a TypeScript utility that inspects version strings for yanked skip issues and returns a precise exit code.

kidac - yanked skip for version strings, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about yanked skip
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/kidac/releases) and [wiki](https://github.com/gomyx/kidac/wiki)

## Getting it

```sh
npm install github:gomyx/kidac
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx kidac sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: numeric pre-release identifiers compare numerically, others lexically, while build metadata after + is ignored for precedence.

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Caret ranges treat 0.x versions differently from 1.x and above.

## Sample output

```
kidac [note] version #1: numeric pre-release identifiers compare numerically, others 
kidac [repair] version #2: build metadata after + is ignored for precedence
kidac [pass] version #3: a leading v is common in tags but not part of the semver gra
kidac [repair] version #4: leading zeros in numeric fields are invalid
kidac [note] version #5: pre-release versions sort before the release with the same c
kidac [pass] version #6: caret ranges treat 0.x versions differently from 1.x and abo
kidac [note] version #7: numeric pre-release identifiers compare numerically, others 
kidac [repair] version #8: build metadata after + is ignored for precedence
kidac [note] version #9: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
