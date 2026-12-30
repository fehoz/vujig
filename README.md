# rahig

rahig is a small TypeScript tool for blake diff on checksums and digests: it reads input, reports what it finds, and exits with a clear status code.

rahig: compact hash utility for blake diff (typescript)

## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Why

The tool exists because truncated digests are common in UIs but weaker. A related trap is that the same file hashed in text mode on Windows can differ.

## Install

```sh
npm install github:fehoz/vujig
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx rahig input.hash
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.hash"]);
console.log(status);
```

Exit status is 0 when every digest passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Hex digests may be upper or lower case for the same value.
- Base64 and base64url encodings differ in two characters and padding.
- SRI strings prefix the algorithm name, which plain digests lack.
