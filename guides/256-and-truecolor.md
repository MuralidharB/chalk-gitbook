# 256 and Truecolor

Chalk supports full 24-bit color where the terminal allows it.

```js
console.log(chalk.hex('#FF8800').bold('Orange'));
console.log(chalk.rgb(123, 45, 67)('Custom RGB'));
console.log(chalk.ansi256(202)('256-color orange'));
```

Background equivalents: `bgHex`, `bgRgb`, `bgAnsi256`.

```js
console.log(chalk.bgHex('#222').hex('#0AF')(' Neon on charcoal '));
```

Chalk automatically downsamples to what the terminal supports — Truecolor →
256 → 16 → no color — so the same code degrades gracefully.
