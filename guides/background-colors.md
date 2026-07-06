# Background colors

Every color has a `bg` form: `bgBlack`, `bgRed`, `bgGreen`, `bgYellow`,
`bgBlue`, `bgMagenta`, `bgCyan`, `bgWhite`, plus the bright variants
(`bgBlackBright` / `bgGray`, …).

```js
console.log(chalk.bgRed.white(' ERROR '));
console.log(chalk.bgGreen.black(' OK '));
```
