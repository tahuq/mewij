# zovog

zovog is a release number utility that orders, ranks and bumps versions following semantic versioning.

## Why `sort` fails

Lexical order ranks release ten below release nine, while so-called natural sorting tends to treat a candidate build as newer than the final one. Automation relying on either will sooner or later publish an outdated artifact.

## Usage

```sh
git tag -l 'v*' | zovog sort
zovog compare 5.0.0-alpha.9 5.0.0-alpha.10
zovog bump major 0.8.1
git tag -l | zovog max --stable
```

The comparison subcommand answers with a two letter verdict.

## Ordering rules

- The three core components are numeric, never textual.
- Any suffix after a hyphen ranks below the finished release.
- Dot separated prerelease pieces are examined in order.
- Digit-only pieces use arithmetic order and lose against words.
- If one list is a prefix of the other, the extended one is greater.
- Anything following `+` has no influence on rank.

## Leniency

Real repositories are sloppy, with `v` prefixes, two-part numbers and zero padding. Out of the box the prefix is tolerated and preserved, whereas other deviations are refused with the offending row identified. Enable `--coerce` to read `2.4` as `2.4.0`. Discarding entries quietly is avoided, because a missing candidate corrupts the answer.

## Ranges

You can test membership too: `zovog satisfies 2.1.0 '~2.1'` understands caret, tilde and inequality expressions. As with npm, a beta is excluded unless the range itself refers to that exact core triple. Since that rule confuses many, `--why` explains each decision.

## Increments before 1.0

Asking for a major increment from a zero-series graduates you to the first stable number. If your project signals breakage via the middle digit before 1.0, `--zero-minor` keeps you in the zero line.

## Process result

Success returns zero, an unmet range returns one, and garbage input returns two.

## Volume of data

Sorting reads all lines before writing, which is fine for any repository's tag list; a hundred thousand entries take under a second on a laptop.

## Release notes support

The `between` subcommand enumerates versions after the first and up to the second, meaning everything a person gains by upgrading. Feed it to git to draft migration text.

## Monorepos

Multi-package codebases tend to namespace their tags. Give `--prefix` the namespace and only matching entries are considered, with that text removed first. Output keeps full names so you can use them directly.

## Design choice

Silent heuristics eventually misfire inside unattended pipelines. An error naming the offending tag costs a minute to resolve, which is much cheaper than retracting a published package that carried the wrong number. Registries often forbid reusing a version at all, so the mistake can outlive the fix by a long way.

## Installing

Distributed as one executable, it fits inside a build container and works purely on the text you give it.
