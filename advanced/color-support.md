# Color support and levels

Chalk auto-detects how much color the current terminal supports and exposes it
as a **level**:

| Level | Meaning            |
| ----- | ------------------ |
| `0`   | Color disabled     |
| `1`   | Basic 16 colors    |
| `2`   | 256 colors         |
| `3`   | Truecolor (16m)    |

```js
import chalk from 'chalk';

console.log(chalk.level); // e.g. 3
```

You can override detection with the `FORCE_COLOR` environment variable
(`FORCE_COLOR=0` disables, `FORCE_COLOR=3` forces Truecolor), or by importing
`supportsColor`:

```js
import {supportsColor} from 'chalk';

if (supportsColor && supportsColor.has256) {
  console.log('256-color capable');
}
```
