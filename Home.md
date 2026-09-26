# console-toolkit

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/console-toolkit.svg
[npm-url]: https://npmjs.org/package/console-toolkit
[node-ci-img]: https://github.com/uhop/console-toolkit/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/console-toolkit/actions/workflows/tests.yml

`console-toolkit` is a toolkit for producing rich console output.
Build compelling [TUI](https://en.wikipedia.org/wiki/Text-based_user_interface) and
[CLI](https://en.wikipedia.org/wiki/Command-line_interface) applications with ease.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/console-toolkit)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fconsole-toolkit&type=wikis).

# Documentation

Start with [Concepts](./Concepts) &mdash; the mental model behind the toolkit: text containers, styling, and how the modules compose.

**Text containers**

- [strings](./Package:-strings) &mdash; string array utilities (the simplest text container).
- [box](./Module:-box) &mdash; the `Box` text container.
- [panel](./Module:-panel) &mdash; the `Panel` text container.

**Styling**

- [style](./Module:-style) &mdash; colors and text styles (a central module of the toolkit).
- [ANSI](./Package:-ansi) &mdash; low-level [ANSI escape sequences](https://en.wikipedia.org/wiki/ANSI_escape_code):
  [CSI](https://en.wikipedia.org/wiki/ANSI_escape_code#CSIsection) and
  [SGR](https://en.wikipedia.org/wiki/ANSI_escape_code#SGR) (colors, text styles).
- [themes](./Package:-themes) &mdash; line and block themes.

**Drawing**

- [draw-block](./Module:-draw-block) &mdash; draw filled blocks and frames.
- [draw-block-frac](./Module:-draw-block-frac) &mdash; draw fractional blocks using 1/8th-step Unicode characters.
- [symbols](./Module:-symbols) &mdash; curated Unicode symbols for console output.
- [alphanumeric](./Package:-alphanumeric) &mdash; decorative Unicode number and letter sets.
- [plot](./Package:-plot) &mdash; bitmap plotting.
- [turtle](./Package:-turtle) &mdash; [Turtle graphics](https://en.wikipedia.org/wiki/Turtle_graphics) for vector line drawing.

**Complex visuals**

- [charts](./Package:-charts) &mdash; bar and column charts and their themes.
- [table](./Package:-table) &mdash; fancy tables.

**Dynamic output**

- [spinner](./Package:-spinner) &mdash; spinner animations.
- [progress-bar](./Package:-progress-bar) &mdash; one-line progress bars with skins and colors, including moving bars for work with no known total.
- [output](./Package:-output) &mdash; output helpers: streaming, in-place updates.

**Project**

- [Release notes](./Release-notes) &mdash; full release history.
