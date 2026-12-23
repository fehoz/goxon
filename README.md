# goxon

The goxon package is a small TS terminal checker for JavaScript Object Notation structure rules, capping reports at 5002 unless changed.

goxon: a minimal JavaScript Object Notation structure checker (TS)

## Running the command

```sh
npx goxon input.json
```
As a library:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```
The process returns 0 if all documents are fine, 1 if anything deserves a look, and 2 when the input is invalid.

## Setup

```sh
npm install github:fehoz/goxon
```
No runtime packages; tried on Node 20+.

## Switches

| Switch | Behaviour |
|---|---|
| `--max N` | process no more than N documents |
| `--fix` | save a repaired version alongside the original |
| `--stdin` | take input from stdin rather than a path |

## Motivation

This trouble tends to surface only in corner cases, so mistakes come easily: RFC 8259 permits repeated names in an object although the majority of parsers retain just the final value, and JavaScript will print NaN and Infinity despite JSON forbidding both.

## Tricky situations covered

- Arrays nested very far down may overflow the stack of a recursive parser.
- Since objects have no meaningful key order, canonical text requires deliberate sorting.
- Lots of rigid parsers fail when a UTF-8 BOM precedes the opening brace.

## Questions and answers

**Should I pick a larger package instead?**
Do so if it is in your project already. This one targets scripts and build jobs, where reviewing one file is simpler.

**How does it cope with huge files?**
Where the format permits, documents are streamed, keeping memory use fairly level.

**Are my JSON files altered?**
Just when you pass `--fix`, and even then the result goes to a separate file, leaving the original as it was.

**Will repeated runs match?**
They will. Results are ordered, so identical input gives identical text both times.


## Sending changes

Compact patches that include a test are appreciated.

## JSON pitfalls in brief

RFC 8259 permits repeated object names, yet the majority of parsers retain just the final value. JavaScript will print NaN and Infinity although JSON forbids both. Very deep arrays may overflow a recursive parser's stack. Object key order carries no meaning, so canonical text requires deliberate sorting. A UTF-8 BOM before the opening brace trips many rigid parsers. Read as IEEE-754 doubles, whole numbers beyond 2^53 are no longer exact.

## Sample findings

```
goxon: document 1: warn - duplicate object keys are legal per RFC 8259 but most parser
goxon: document 2: fix - NaN and Infinity are not valid JSON even though JavaScript c
goxon: document 3: warn - deeply nested arrays can exhaust a recursive parser's stack
goxon: document 4: warn - key order is not significant, so canonical output needs an e
```
## Test suite

Each pitfall runs through index.ts and must match a saved report byte for byte. Add both files for any bug you repair.

## Principles

Ambiguous input is reported instead of being silently interpreted. Out of the box it is rigorous, and switches loosen it. Problems with the run go to stderr, while results go to stdout.

## Releases

- 0.1.0: the initial version.

## More reading

- [How to use it](./USAGE.md): switches and return codes
- [How it is built](./DESIGN.md): scope and report format
- [Questions people ask](./FAQ.md): answers about the lightweight schema check
- [Release notes](./CHANGELOG.md): per-version differences
- [Worked samples](./EXAMPLES.md): inputs with their output
- [Downloads](https://github.com/fehoz/goxon/releases) plus the [project wiki](https://github.com/fehoz/goxon/wiki)
