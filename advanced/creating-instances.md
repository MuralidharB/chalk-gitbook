# Creating Chalk instances

Import the `Chalk` class to create an instance with an explicit color level —
useful when you want output independent of auto-detection (for tests, or to
force a level for a specific stream):

```js
import {Chalk} from 'chalk';

const chalk = new Chalk({level: 3}); // force Truecolor
console.log(chalk.hex('#BADA55')('Always colorful'));
```

Passing `{level: 0}` gives you a no-op instance that returns strings unchanged —
handy for conditionally disabling color without branching every call site.
