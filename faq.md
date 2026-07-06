# FAQ

### My colors don't show up. Why?

Most often the output isn't a TTY (it's piped or captured), so Chalk disables
color. Force it with `FORCE_COLOR=1`, or construct `new Chalk({level: 1})`.

### Does Chalk work in the browser?

Chalk targets terminals. For browser consoles, the ANSI codes won't render.

### Why not a smaller library?

Size isn't the only axis. Chalk trades a few kilobytes for careful color
detection, a chainable API, and years of stability. If bytes are your only
constraint, smaller alternatives exist.

### Who uses Chalk?

Chalk is used by a large share of the npm CLI ecosystem — test runners,
bundlers, linters, and framework CLIs. This project is grateful to its sponsors,
who are listed on the GitHub repository.
