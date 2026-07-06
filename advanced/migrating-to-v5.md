# Migrating to v5

Chalk 5 is a clean ESM release. The behavior of the styling API is unchanged;
the packaging and a couple of extras changed.

- **ESM only.** Replace `require('chalk')` with `import chalk from 'chalk'`.
  Node.js 16+ is required.
- **Template literals removed.** `` chalk`{red x}` `` no longer works — move to
  the function API or install `chalk-template`.
- **`chalk.level`** is still the way to read/set the color level; the `Chalk`
  class replaces the old `new chalk.Instance()`.

{% hint style="success" %}
If you only ever used `chalk.color(...)` calls, migration is just switching to
`import`. Everything else is the same.
{% endhint %}
