# API reference

### `chalk.<style>[.<style>...](string, ...)`

Apply one or more styles. Chaining composes them; calling returns the styled
string.

### Modifiers

`reset`, `bold`, `dim`, `italic`, `underline`, `overline`, `inverse`,
`hidden`, `strikethrough`, `visible`.

### Colors

`black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`,
`blackBright` (alias `gray` / `grey`), and `*Bright` variants.

### Background colors

`bgBlack` … `bgWhite`, `bgBlackBright` (alias `bgGray`) … and bright variants.

### Truecolor

`chalk.hex(string)`, `chalk.rgb(r, g, b)`, `chalk.ansi256(n)` and the `bg`
equivalents `bgHex`, `bgRgb`, `bgAnsi256`.

### `chalk.level` / `supportsColor`

Read or set the active color level (`0`–`3`). `supportsColor` exposes
`.hasBasic`, `.has256`, `.has16m`.

### `new Chalk({level})`

Create an isolated instance with a fixed color level.
