# Using fegus

This usage guide shows how to run fegus on cron schedules, from a one-off step count check to a step in a CI job.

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

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--report json` | print findings as one JSON object per line |
