# Basic usage

Import the default export and call a style as a function:

```js
import chalk from 'chalk';

console.log(chalk.blue('Hello world!'));
console.log(chalk.red.bold('Error:'), 'something went wrong');
```

Styles are just functions that return a styled string, so you can store and
reuse them:

```js
const error = chalk.bold.red;
const warning = chalk.hex('#FFA500');

console.log(error('Build failed'));
console.log(warning('Deprecation notice'));
```
