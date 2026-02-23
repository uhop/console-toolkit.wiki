The `themes` package defines symbol collections for drawing lines, blocks, tables, and charts.

# Theme definition

The theme structure is defined as follows:

- `t` &mdash; the top row of a table consisting of three symbols: the top-left symbol,
  the top-middle symbol, and the top-right symbol.
- `m` &mdash; the middle row of a table consisting of three symbols: the middle-left symbol,
  the middle-middle symbol, and the middle-right symbol.
- `b` &mdash; the bottom row of a table consisting of three symbols: the bottom-left symbol,
  the bottom-middle symbol, and the bottom-right symbol.
- `v` &mdash; the vertical separators consisting of three symbols: the left vertical separator,
  the internal vertical separator, and the right vertical separator.
- `h` &mdash; the horizontal separators consisting of three symbols: the top horizontal
  separator, the internal horizontal separator, and the bottom horizontal separator.
- `w` &mdash; the width of a symbol. The default value is 1.
- `f` &mdash; the fill symbol. The default value is a space (` `). It is used to fill the interior of
  a box by box drawing functions.

`t`, `m`, `b`, and `v` should have the same width (`w`) for each symbol. `h` should have
three symbols of length 1.

A theme object can define multiple sub-themes. Sub-theme `1` typically uses single-line symbols;
`2` uses double or bold lines. Sub-themes can be combined (e.g., horizontal `2` with vertical `1`).
Available sub-themes and valid combinations depend on the theme.

Example (from [themes/lines/ascii.js](https://github.com/uhop/console-toolkit/blob/main/src/themes/lines/ascii.js)):

```js
import {populateTheme} from 'console-toolkit/themes/utils.js';

export const theme = {};

const table11 = {t: '+++', m: '+++', b: '+++', v: '|||', h: '---'},
  table21 = {t: '+++', m: '+++', b: '+++', v: '|||', h: '==='};

populateTheme(theme, table11, 1, 1); // can draw 1 and 1 together
populateTheme(theme, table21, 2, 1); // can draw 2 and 1 together

// It will produce the following box:

// +-------+
// |       |
// |       |
// |       |
// +-------+

// It will produce the following table:

// +---+---+
// |   |   |
// +---+---+
// |   |   |
// +---+---+

// The "double" version will use double horizontal lines:

// +===+===+
// |   |   |
// +===+===+
// |   |   |
// +===+===+
```

# Line themes

All themes export their theme object as the default export.

All examples below were generated using [scripts/table-theme.js](https://github.com/uhop/console-toolkit/blob/main/scripts/table-theme.js).

## Unicode

### `themes/lines/unicode.js`

```text
h: 1 - v: 1  h: 2 - v: 1  h: 1 - v: 2  h: 2 - v: 2
┌────┬────┐  ╓────╥────╖  ╒════╤════╕  ╔════╦════╗
│ lt │ rt │  ║ lt ║ rt ║  │ lt │ rt │  ║ lt ║ rt ║
├────┼────┤  ╟────╫────╢  ╞════╪════╡  ╠════╬════╣
│ lb │ rb │  ║ lb ║ rb ║  │ lb │ rb │  ║ lb ║ rb ║
└────┴────┘  ╙────╨────╜  ╘════╧════╛  ╚════╩════╝
```

### `themes/lines/unicode-bold.js`

```text
h: 1 - v: 1  h: 2 - v: 1  h: 1 - v: 2  h: 2 - v: 2
┌────┬────┐  ┎────┰────┒  ┍━━━━┯━━━━┑  ┏━━━━┳━━━━┓
│ lt │ rt │  ┃ lt ┃ rt ┃  │ lt │ rt │  ┃ lt ┃ rt ┃
├────┼────┤  ┠────╂────┨  ┝━━━━┿━━━━┥  ┣━━━━╋━━━━┫
│ lb │ rb │  ┃ lb ┃ rb ┃  │ lb │ rb │  ┃ lb ┃ rb ┃
└────┴────┘  ┖────┸────┚  ┕━━━━┷━━━━┙  ┗━━━━┻━━━━┛
```

### `themes/lines/unicode-rounded.js`

```text
h: 1 - v: 1  h: 2 - v: 1  h: 1 - v: 2  h: 2 - v: 2
╭────┬────╮  ╓────╥────╖  ╒════╤════╕  ╔════╦════╗
│ lt │ rt │  ║ lt ║ rt ║  │ lt │ rt │  ║ lt ║ rt ║
├────┼────┤  ╟────╫────╢  ╞════╪════╡  ╠════╬════╣
│ lb │ rb │  ║ lb ║ rb ║  │ lb │ rb │  ║ lb ║ rb ║
╰────┴────╯  ╙────╨────╜  ╘════╧════╛  ╚════╩════╝
```

## ASCII

### `themes/lines/ascii.js`

```text
h: 1 - v: 1  h: 1 - v: 2
+----+----+  +====+====+
| lt | rt |  | lt | rt |
+----+----+  +====+====+
| lb | rb |  | lb | rb |
+----+----+  +====+====+
```

### `themes/lines/ascii-compact.js`

```text
h: 1 - v: 1  h: 1 - v: 2
 ---- ----    ==== ====
  lt   rt      lt   rt
 ---- ----    ==== ====
  lb   rb      lb   rb
 ---- ----    ==== ====
```

### `themes/lines/ascii-dots.js`

```text
h: 1 - v: 1
...........
: lt : rt :
.....:.....
: lb : rb :
:....:....:
```

### `themes/lines/ascii-girder.js`

```text
h: 1 - v: 1
//====[]====\\
|| lt || rt ||
|]====[]====[|
|| lb || rb ||
\\====[]====//
```

### `themes/lines/ascii-github.js`

```text
h: 1 - v: 1  h: 1 - v: 2
|----|----|  |====|====|
| lt | rt |  | lt | rt |
|----|----|  |====|====|
| lb | rb |  | lb | rb |
|----|----|  |====|====|
```

### `themes/lines/ascii-reddit.js`

```text
h: 1 - v: 1  h: 1 - v: 2
 ----|----    ====|====
  lt | rt      lt | rt
 ----|----    ====|====
  lb | rb      lb | rb
 ----|----    ====|====
```

### `themes/lines/ascii-rounded.js`

```text
h: 1 - v: 1  h: 1 - v: 2
.----.----.  .====.====.
| lt | rt |  | lt | rt |
:----+----:  :====+====:
| lb | rb |  | lb | rb |
'----'----'  '===='===='
```

# Block themes

Block themes are similar to line themes but designed for filled blocks. They typically have
a rectangular frame filled with a full block symbol (not shown in examples).

## Unicode

### `themes/blocks/unicode-half.js`

```text
h: 1 - v: 1
▗▄▄▄▄▄▄▄▄▄▖
▐ lt   rt ▌
▐         ▌
▐ lb   rb ▌
▝▀▀▀▀▀▀▀▀▀▘
```

### `themes/blocks/unicode-thin.js`

```text
h: 1 - v: 1
 ▁▁▁▁▁▁▁▁▁
▕ lt   rt ▏
▕         ▏
▕ lb   rb ▏
 ▔▔▔▔▔▔▔▔▔
```

# `themes/utils.js`

Utilities for building theme objects from definitions.

## Function `populateTheme()`

`populateTheme(lineTheme, tableDefinition, hTheme, vTheme)` populates `lineTheme` with
entries for the given `hTheme`/`vTheme` combination.

- `hTheme` — sub-theme id for the horizontal axis (vertical lines).
- `vTheme` — sub-theme id for the vertical axis (horizontal lines).
- `tableDefinition` — object with `t`, `m`, `b`, `v`, `h`, `w`, `f` (see above).

See any theme file for examples.

## Exports

`populateTheme()` is exported by name. The module has no default export.
