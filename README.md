# xajuw

xajuw is a small TypeScript tool for merkle guard on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

xajuw: compact hash utility for merkle guard (typescript)


## Links

- [Releases](https://github.com/tahuq/gokup/releases) and [wiki](https://github.com/tahuq/gokup/wiki)

## Usage

```sh
npx xajuw input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because line-ending conversion changes the hash of a text file. A related trap is that base64 and base64url encodings differ in two characters and padding.

## Install

```sh
npm install github:tahuq/gokup
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- The same file hashed in text mode on Windows can differ.
- Hex digests may be upper or lower case for the same value.
- SRI strings prefix the algorithm name, which plain digests lack.

## Options

| Flag | What it does |
|---|---|
| `--report json` | print findings as one JSON object per line |
| `--stdin` | read from standard input instead of a file |
| `--quiet` | print nothing, only set the exit code |
| `--fix` | write a corrected copy next to the input |

## Limitations

Locale-specific formats are detected but not converted.

## FAQ

**What about very large inputs?**
It streams digests where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Line-ending conversion changes the hash of a text file. Base64 and base64url encodings differ in two characters and padding. The same file hashed in text mode on Windows can differ. Hex digests may be upper or lower case for the same value. SRI strings prefix the algorithm name, which plain digests lack. Truncated digests are common in UIs but weaker.

## Example report

```
xajuw: digest 1: fix - line-ending conversion changes the hash of a text file
xajuw: digest 2: ok - base64 and base64url encodings differ in two characters and 
xajuw: digest 3: ok - the same file hashed in text mode on Windows can differ
xajuw: digest 4: ok - hex digests may be upper or lower case for the same value
xajuw: digest 5: fix - SRI strings prefix the algorithm name, which plain digests l
xajuw: digest 6: warn - truncated digests are common in UIs but weaker
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

There is no configuration file, only flags. Defaults are strict; flags relax them. Errors go to stderr and findings to stdout.

## Changelog

- 0.1.0: first release.
