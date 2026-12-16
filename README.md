# zucag

zucag exists because sortable sort on UUIDs and IDs kept going wrong in our scripts.

Sortable sort checks for UUIDs and IDs (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/zucag/releases) and [wiki](https://github.com/tahuq/zucag/wiki)

## The problem

ULIDs use Crockford base32 and sort lexically by time. That alone justifies a check. Add the fact that UUID version 7 is time-ordered, version 4 is random.

## Setup

```sh
npm install github:tahuq/zucag
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx zucag sample.uuid
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.uuid"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## Checks

- Uppercase and lowercase hex forms denote the same UUID.
- Byte order of UUIDs differs in some Microsoft formats.
- The nil UUID (all zeros) often slips through validation.
- Some systems store UUIDs with braces or without hyphens.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original UUIDs and IDs?**
Never. Fixes, if requested, go to a new file.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest identifier that shows the problem.

## Reference

ULIDs use Crockford base32 and sort lexically by time. UUID version 7 is time-ordered, version 4 is random. Uppercase and lowercase hex forms denote the same UUID. Byte order of UUIDs differs in some Microsoft formats. The nil UUID (all zeros) often slips through validation. Some systems store UUIDs with braces or without hyphens.

## Example run

```
[OK] zucag identifier=1 ULIDs use Crockford base32 and sort lexically by time
[FIXABLE] zucag identifier=2 UUID version 7 is time-ordered, version 4 is random
[FIXABLE] zucag identifier=3 uppercase and lowercase hex forms denote the same UUID
[WARN] zucag identifier=4 byte order of UUIDs differs in some Microsoft formats
[FIXABLE] zucag identifier=5 the nil UUID (all zeros) often slips through validation
[WARN] zucag identifier=6 some systems store UUIDs with braces or without hyphens
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

zucag only handles sortable sort for UUIDs and IDs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
