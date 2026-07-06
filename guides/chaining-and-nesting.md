# Chaining and nesting

Chain any number of styles — they apply left to right:

```js
console.log(chalk.blue.bgWhite.bold('Header'));
```

Nest styles by calling one inside another. Chalk resets correctly at each
boundary:

```js
console.log(chalk.red('A red line with a ' + chalk.underline.bgBlue('nested') + ' word.'));
```

{% hint style="info" %}
The tagged-template-literal syntax (`` chalk`{red foo}` ``) was **removed in
Chalk 5**. Use the function API, or the separate `chalk-template` package.
{% endhint %}
