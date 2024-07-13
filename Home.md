`console-toolkit` is a toolkit that provides a set of utilities to produce fancy console output.
Create a compelling user experience with [TUI](https://en.wikipedia.org/wiki/Text-based_user_interface),
write [CLI](https://en.wikipedia.org/wiki/Command-line_interface) applications with ease.

To learn more start with the [Concepts](./Concepts) document.

The modules of the toolkit are:

* Text containers:
  * [strings](./Package:-strings) &mdash; a set of utilities to work with strings.
    * It is the simplest text container of the toolkit: an array of strings.
  * [box](./Module:-box) &mdash; the `Box` text container.
  * [panel](./Module:-panel) &mdash; the `Panel` text container.
* [style](./Module:-style) &mdash; a set of utilities to work with colors and text styles.
  * This is one of the central modules of the toolkit.
* Draw blocks:
  * [draw-block](./Module:-draw-block) &mdash; a set of utilities to draw blocks.
  * [draw-block-frac](./Module:-draw-block-frac) &mdash; a set of utilities to draw fractional blocks.
    * Yes, it is possible!
* [symbols](./Module:-symbols) &mdash; the curated set of Unicode symbols to spice up your console output.

The packages of the toolkit are:

* [ANSI](./Package:-ansi) &mdash; a set of utilities to produce
  [ANSI escape sequences](https://en.wikipedia.org/wiki/ANSI_escape_code), specifically
  [CSI](https://en.wikipedia.org/wiki/ANSI_escape_code#CSIsection) and
  [SGR](https://en.wikipedia.org/wiki/ANSI_escape_code#SGR) escape sequences.
  * This is one of the most important packages of the toolkit used for colors and text styles.
* [alphanumeric](./Package:-alphanumeric) &mdash; the curated set of Unicode symbols to produce decorated
  output, e.g., numbers.
* Drawing helpers:
  * [plot](./Package:-plot) &mdash; a set of utilities to draw bitmaps.
  * [turtle](./Package:-turtle) &mdash; an implementation of the [Turtle graphics](https://en.wikipedia.org/wiki/Turtle_graphics) to draw vector-based (line-based) graphics.
* [themes](./Package:-themes) &mdash; a collection of line- and block-based themes for console output.
* [spinner](./Package:-spinner) &mdash; spinners and utilities to produce an updatable texts.
* Complex visuals:
  * [charts](./Package:-charts) &mdash; bar/column charts and their themes.
  * [table](./Package:-table) &mdash; fancy tables.
* [output](./Package:-output) &mdash; helpers to output text containers and create updatable displays.

