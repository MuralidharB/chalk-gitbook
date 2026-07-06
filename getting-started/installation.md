# Installation

Install Chalk from npm:

```sh
npm install chalk
```

Chalk 5 requires **Node.js 16 or later** and is published as an **ES module**.

```js
import chalk from 'chalk';

console.log(chalk.green('Success!'));
```

{% hint style="warning" %}
`const chalk = require('chalk')` will throw in Chalk 5 — it is ESM-only. Use
`import`, or pin to `chalk@4` if you cannot migrate yet.
{% endhint %}
