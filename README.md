# guxoq

guxoq grew out of a script I kept copying between projects to handle bool diff in environment files.

guxoq: compact env utility for bool diff (typescript)

## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Usage

```sh
npx guxoq input.env
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.env"]);
console.log(status);
```

Exit status is 0 when every variable passes, 1 when something needs attention, 2 on bad input.

## Why

The tool exists because secrets end up in .env files that get committed. A related trap is that .env files have no single standard for quoting or escaping.

## Install

```sh
npm install github:fehoz/vujig
```

No runtime dependencies. Tested with Node 20+.

## Edge cases it handles

- Duplicate keys silently override earlier ones.
- Variable expansion like ${VAR} is loader-specific.
- Multi-line values need quotes and are often mishandled.
