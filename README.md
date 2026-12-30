# fegus

fegus grew out of a script I kept copying between projects to handle step count in cron schedules.

fegus: compact cron utility for step count (typescript)

## Links

- [Releases](https://github.com/fehoz/vujig/releases) and [wiki](https://github.com/fehoz/vujig/wiki)

## Why

Two details cause most bugs here. First, daylight-saving transitions can skip or repeat a scheduled hour. Second, quiet hours spanning midnight need wrap-around logic.

## Usage

```sh
npx fegus input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.
- Time zones must be explicit or the host clock decides.
- @reboot and other macros are not portable across schedulers.

## Install

```sh
npm install github:fehoz/vujig
```

No runtime dependencies. Tested with Node 20+.
