# Introduction

> Terminal string styling done right.

**Chalk** is a small, expressive library for adding color and style to text in
your terminal — foreground and background colors, bold, dim, underline, and
more — with a clean chainable API and zero dependencies.

{% hint style="info" %}
Chalk 5 is **ESM-only**. If your project still uses CommonJS `require()`, either
stay on Chalk 4 or migrate your project to ESM. See
[Migrating to v5](advanced/migrating-to-v5.md).
{% endhint %}

## Why Chalk

Every few months another tiny coloring package shows up promising to be smaller
or faster. Chalk optimizes for something different: an API that reads like plain
English, correct behavior across the messy reality of terminals, and stability
you can build on for years. It powers the output of tens of thousands of CLIs,
which is exactly why its defaults are conservative and its color detection is
careful. Reach for Chalk when the developer experience of your tool matters as
much as its bytes.

## Highlights

- Expressive, chainable API
- Highly performant, no dependencies
- Nest styles freely
- 256 / Truecolor support
- Auto-detects terminal color support
- Doesn't extend `String.prototype`
