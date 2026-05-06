# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/console-toolkit.svg
[npm-url]: https://npmjs.org/package/console-toolkit
[node-ci-img]: https://github.com/uhop/console-toolkit/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/console-toolkit/actions/workflows/tests.yml

`console-toolkit` is a toolkit for producing rich console output.
Build compelling [TUI](https://en.wikipedia.org/wiki/Text-based_user_interface) and
[CLI](https://en.wikipedia.org/wiki/Command-line_interface) applications with ease.

Start with the [Concepts](./Concepts) page to learn more.

Modules:

- Text containers:
  - [strings](./Package:-strings) &mdash; string array utilities (the simplest text container).
  - [box](./Module:-box) &mdash; the `Box` text container.
  - [panel](./Module:-panel) &mdash; the `Panel` text container.
- [style](./Module:-style) &mdash; colors and text styles (a central module of the toolkit).
- Draw blocks:
  - [draw-block](./Module:-draw-block) &mdash; draw filled blocks and frames.
  - [draw-block-frac](./Module:-draw-block-frac) &mdash; draw fractional blocks using 1/8th-step Unicode characters.
- [symbols](./Module:-symbols) &mdash; curated Unicode symbols for console output.

Packages:

- [ANSI](./Package:-ansi) &mdash; low-level [ANSI escape sequences](https://en.wikipedia.org/wiki/ANSI_escape_code):
  [CSI](https://en.wikipedia.org/wiki/ANSI_escape_code#CSIsection) and
  [SGR](https://en.wikipedia.org/wiki/ANSI_escape_code#SGR) (colors, text styles).
- [alphanumeric](./Package:-alphanumeric) &mdash; decorative Unicode number and letter sets.
- Drawing helpers:
  - [plot](./Package:-plot) &mdash; bitmap plotting.
  - [turtle](./Package:-turtle) &mdash; [Turtle graphics](https://en.wikipedia.org/wiki/Turtle_graphics) for vector line drawing.
- [themes](./Package:-themes) &mdash; line and block themes.
- [spinner](./Package:-spinner) &mdash; spinner animations.
- Complex visuals:
  - [charts](./Package:-charts) &mdash; bar/column charts and their themes.
  - [table](./Package:-table) &mdash; fancy tables.
- [output](./Package:-output) &mdash; output helpers: streaming, in-place updates.
