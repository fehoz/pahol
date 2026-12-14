# pahol

pahol grew out of a script I kept copying between projects to handle dup assign in environment files.

pahol: compact env utility for dup assign (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/pahol/releases)
- [Wiki](https://github.com/fehoz/pahol/wiki)

## Install

```sh
npm install github:fehoz/pahol
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pahol input.env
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
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N variables |
| `--quiet` | print nothing, only set the exit code |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: export prefixes are accepted by some loaders and not others, and duplicate keys silently override earlier ones.

## Edge cases it handles

- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
- .env files have no single standard for quoting or escaping.

## FAQ

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Export prefixes are accepted by some loaders and not others. Duplicate keys silently override earlier ones. Variable expansion like ${VAR} is loader-specific. Multi-line values need quotes and are often mishandled. .env files have no single standard for quoting or escaping. Secrets end up in .env files that get committed.

## Example report

```
pahol: variable 1: fix - export prefixes are accepted by some loaders and not others
pahol: variable 2: warn - duplicate keys silently override earlier ones
pahol: variable 3: ok - variable expansion like ${VAR} is loader-specific
pahol: variable 4: ok - multi-line values need quotes and are often mishandled
pahol: variable 5: ok - .env files have no single standard for quoting or escaping
pahol: variable 6: fix - secrets end up in .env files that get committed
pahol: variable 7: fix - export prefixes are accepted by some loaders and not others
pahol: variable 8: ok - duplicate keys silently override earlier ones
pahol: variable 9: ok - variable expansion like ${VAR} is loader-specific
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. Defaults are strict; flags relax them. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
