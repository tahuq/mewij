# mewij

mewij validates media types for type stats and reports problems in a stable, sortable format.

Type stats checks for media types (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/mewij/releases) and [wiki](https://github.com/tahuq/mewij/wiki)

## The problem

What goes wrong in practice: application/octet-stream is the safe default for unknown binary data; and separately, multipart boundaries must not appear inside any part body.

## Setup

```sh
npm install github:tahuq/mewij
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx mewij sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |

## Checks

- File extensions map to types differently across operating systems.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- Parameters like charset are part of the media type and change its meaning.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Application/octet-stream is the safe default for unknown binary data. Multipart boundaries must not appear inside any part body. File extensions map to types differently across operating systems. Browsers sniff content and may ignore a declared type unless nosniff is set. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be.

## Example run

```
[OK] mewij type=1 application/octet-stream is the safe default for unknown bin
[OK] mewij type=2 multipart boundaries must not appear inside any part body
[WARN] mewij type=3 file extensions map to types differently across operating sy
[WARN] mewij type=4 browsers sniff content and may ignore a declared type unless
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Fails closed; options open it up. Unclear input is flagged rather than interpreted.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

mewij only handles type stats for media types. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
