The `table` package draws tables with theme support, cell alignment, merged cells, and more.

# `table/index.js`

The main user-facing module: [table/index.js](https://github.com/uhop/console-toolkit/blob/main/src/table/index.js).
Re-exports:

- `draw` &mdash; draws table borders. Re-exported from `table/draw-borders.js`.
- `Table` &mdash; the table class. Re-exported from `table/table.js`.

The default export is the `Table.make()` function that helps to define a table.

# `table/draw-borders.js`

[table/draw-borders.js](https://github.com/uhop/console-toolkit/blob/main/src/table/draw-borders.js)
generates table borders as a `Box`. Used internally by the `table` package.

## Function `draw()`

`draw()` draws table borders using a line theme, axis definitions, and skip lists (for merged cells). Returns a `Box`.

`draw(theme, hAxis, vAxis, options)` has the following arguments:

- `theme` &mdash; the table theme. See [line themes](./Package:-themes#line-themes) for details.
- `hAxis` &mdash; the horizontal axis represented as an array of cells and borders.
- `vAxis` &mdash; the vertical axis represented as an array of cells and borders.
- `options` &mdash; the table options:
  - `skip` &mdash; an array of rectangles to skip borders. Defaults to an empty array (`[]`).
    - Rectangles are defined as `{x, y, width, height}` in terms of axes' indices. `width` and
      `height` are exclusive.
  - `symbol` &mdash; the character used to fill the interior of cells. Defaults to a space (`' '`).

An axis is an array where even indices (0, 2, ...) are borders (sub-theme values, typically `1` or `2`;
`0` means no line) and odd indices (1, 3, ...) are cell sizes in characters.

Example — drawing frames with different styles (no cells):

```js
import drawTable from 'console-toolkit/table/draw-borders.js';
import lineTheme from 'console-toolkit/themes/lines/unicode.js';

const box1 = drawTable(lineTheme, [1, 0, 1], [1, 0, 1]);
const box2 = drawTable(lineTheme, [2, 0, 2], [2, 0, 2]);
const box3 = drawTable(lineTheme, [1, 0, 2], [1, 0, 2]);
const box4 = drawTable(lineTheme, [2, 0, 1], [2, 0, 1]);

const box = box1.padRight(2).addRight(box2).padRight(2).addRight(box3).padRight(2).addRight(box4);
for (const line of box.box) console.log(line);
```

It produces the following output:

```text
┌┐  ╔╗  ┌╖  ╔╕
└┘  ╚╝  ╘╝  ╙┘
```

`skip` can have rectangles to skip borders in terms of axes' indices:

```js
import drawTable from 'console-toolkit/table/draw-borders.js';
import lineTheme from 'console-toolkit/themes/lines/unicode.js';

const box = drawTable(lineTheme, [1, 1, 1, 1, 2, 1, 2], [1, 1, 1, 1, 2, 1, 2], {
  skip: [
    {x: 1, y: 1, width: 3, height: 1},
    {x: 1, y: 3, width: 1, height: 3},
    {x: 3, y: 3, width: 3, height: 1}
  ]
});
for (const line of box.box) console.log(line);
```

The output is:

```text
┌───╥─╖
│   ║ ║
├─┬─╨─╢
│ │   ║
│ ╞═╦═╣
│ │ ║ ║
╘═╧═╩═╝
```

## Exports

The module exports `draw()` by name and as the default export.

# `table/table.js`

[table/table.js](https://github.com/uhop/console-toolkit/blob/main/src/table/table.js)
provides the `Table` class.

## Class `Table`

`Table` holds table data and produces text containers (strings, `Box`, or `Panel`).

Members:

| Name                                    | Return type | Description                        |
| --------------------------------------- | ----------- | ---------------------------------- |
| `constructor(data, lineTheme, options)` | `Table`     | Creates a new table.               |
| `hAxis`                                 | array       | The horizontal axis.               |
| `vAxis`                                 | array       | The vertical axis.                 |
| `widths`                                | array       | The widths of the cells.           |
| `heights`                               | array       | The heights of the cells.          |
| `cells`                                 | 2D array    | The cells of the table.            |
| `draw(options)`                         | `Panel`     | Draws the table.                   |
| `toPanel(options)`                      | `Panel`     | An alias for `draw()`              |
| `toBox(options)`                        | `Box`       | Returns a box containing the table |
| `toStrings(options)`                    | strings     | Returns an array of strings        |

Tables are typically created via `Table.make()`. You can then adjust these properties before drawing:

- `hAxis` &mdash; the horizontal axis represented as an array of vertical borders.
  For example, if your table has two columns, then `hAxis` will be an array of three borders.
  A value can be `0` (no line), or a line sub-theme value, typically `1` (single line) or
  `2` (double/thick line).
- `vAxis` &mdash; the vertical axis represented as an array of horizontal borders similar to `hAxis`.
- `widths` &mdash; the widths of the cells for each column in characters not counting the borders
  and the cell padding.
- `heights` &mdash; the heights of the cells for each row in characters similar to `widths`.

Changes are reflected when `draw()` is called.

`data` is a 2D array of values or objects representing cells. The values can be:

- `null` &mdash; an empty cell
- An object with the following properties:
  - `value` &mdash; the value of the cell. It can be a text container or any value that can be
    converted to a string or a text container.
  - `width` &mdash; the width of the cell. Defaults to 1.
  - `height` &mdash; the height of the cell. Defaults to 1.
  - `align` &mdash; the alignment of the cell.
- Any other value &mdash; the value of the cell, which will be converted to a text container
  (a number, a string, etc).

`align` is a string that encodes the horizontal and vertical alignments of the cell.
The first character is the horizontal alignment and the second character is the vertical.

The first character can be one of: `l`, `c`, `r` (left, center, right) or `d` (default).
The second character can be one of: `t`, `c`, `b` (top, center, bottom). If the second
character is omitted, it assumed to be `d` (use the default).

`constructor()`'s `options` argument is an object with the following properties:

- `hAxis` &mdash; the horizontal axis represented as an array of cells and borders. Defaults to 1.
  - If it is a scalar value, it is repeated for all vertical lines.
- `vAxis` &mdash; the vertical axis represented as an array of cells and borders. Defaults to 1.
  - If it is a scalar value, it is repeated for all horizontal lines.
- `hAlign` &mdash; the horizontal alignment of the table represented as an array. Defaults to `d`.
  - If it is a scalar value, it is repeated for all cells.
- `vAlign` &mdash; the vertical alignment of the table represented as an array. Defaults to `d`.
  - If it is a scalar value, it is repeated for all cells.
- `hMin` &mdash; minimum column widths as an array. Defaults to 0.
  - If scalar, applied to all columns.
- `vMin` &mdash; minimum row heights as an array. Defaults to 0.
  - If scalar, applied to all rows.
- `cellPadding` &mdash; the padding of the cells represented as an object: `{l, r, t, b}`.
  - Defaults to `{l: 1, r: 1, t: 0, b: 0}`.

`draw()`, `toPanel()`, `toBox()`, and `toStrings()` share the same `options`:

- `lineState` &mdash; the style state of the table lines. Defaults to `style.dim`.

`Table.make()` is the most common way to create a table. It preprocesses data
according to `options` and builds the necessary internal objects.

`Table.make(data, lineTheme, options, overrides)` has the following arguments:

- `data` &mdash; the table data. See the `data` argument of the `Table` constructor.
- `lineTheme` &mdash; the table line theme. See the `lineTheme` argument of the `Table` constructor.
- `options` &mdash; the table options. It can have the following properties:
  - `states` &mdash; an object, which provides style states for cells:
    - `data` &mdash; the style state of the data cells.
    - `rowOdd` &mdash; the style state for data cells in the odd rows.
    - `rowEven` &mdash; the style state for data cells in the even rows.
    - `columnOdd` &mdash; the style state for data cells in the odd columns.
    - `columnEven` &mdash; the style state for data cells in the even columns.
    - `rowFirst` &mdash; the style state for the first row.
    - `rowLast` &mdash; the style state for the last row.
    - `columnFirst` &mdash; the style state for the first column.
    - `columnLast` &mdash; the style state for the last column.
  - `hTheme` &mdash; the table horizontal theme. See the `hTheme` argument of the `Table` constructor.
  - `vTheme` &mdash; the table vertical theme. See the `vTheme` argument of the `Table` constructor.
  - `borderTop` &mdash; the theme for the table top border.
  - `borderRight` &mdash; the theme for the table right border.
  - `borderBottom` &mdash; the theme for the table bottom border.
  - `borderLeft` &mdash; the theme for the table left border.
  - `columnFirst` &mdash; the theme for the first column.
  - `columnLast` &mdash; the theme for the last column.
  - `rowFirst` &mdash; the theme for the first row.
  - `rowLast` &mdash; the theme for the last row.
  - `vDataSep` &mdash; the theme for the vertical data separator.
  - `hDataSep` &mdash; the theme for the horizontal data separator.
  - `hAlignDefault` &mdash; the default horizontal alignment. Defaults to `l`.
  - `hLeft` &mdash; the array of column numbers to be left-aligned. Defaults to `[]`.
  - `hCenter` &mdash; the array of column numbers to be centered. Defaults to `[]`.
  - `hRight` &mdash; the array of column numbers to be right-aligned. Defaults to `[]`.
  - `vAlignDefault` &mdash; the default vertical alignment. Defaults to `t`.
  - `vTop` &mdash; the array of row numbers to be top-aligned. Defaults to `[]`.
  - `vCenter` &mdash; the array of row numbers to be centered. Defaults to `[]`.
  - `vBottom` &mdash; the array of row numbers to be bottom-aligned. Defaults to `[]`.
  - `hMinDefault` &mdash; the default minimum width of the cells. Defaults to 0.
  - `hMin` &mdash; the object, which associates a minimal width with a column number. Defaults to `{}`.
  - `vMinDefault` &mdash; the default minimum height of the cells. Defaults to 0.
  - `vMin` &mdash; the object, which associates a minimal height with a row number. Defaults to `{}`.
- `overrides` &mdash; an object, which provides overrides for the `options` argument of
  the `Table` constructor.

### Example

```js
import makeTable from 'console-toolkit/table/index.js';
import lineTheme from 'console-toolkit/themes/lines/unicode-rounded.js';
import {s} from 'console-toolkit/style.js';

const data = [
  [null, 'Quarter', 'Number'],
  [{value: 'Year\n2024', height: 4, align: 'dc'}, 'I', 31],
  [null, 'II', 41],
  [null, 'III', 59],
  [null, 'IV', 26],
  [{value: 'Total:', width: 2, align: 'r'}, null, s`{{bold}}157`]
];

const table = makeTable(data, lineTheme, {
  hCenter: [1],
  hRight: [2],
  columnLast: '2',
  rowFirst: '2',
  rowLast: '2',
  hDataSep: 0,
  states: {
    rowFirst: s`{{bold}}`,
    rowLast: s`{{bright.cyan}}`
  }
});

for (const line of table.toStrings()) console.log(line);
```

The output is:

```text
╭──────┬─────────╥────────╮
│      │ Quarter ║ Number │
╞══════╪═════════╬════════╡
│      │    I    ║     31 │
│ Year │   II    ║     41 │
│ 2024 │   III   ║     59 │
│      │   IV    ║     26 │
╞══════╧═════════╬════════╡
│         Total: ║    157 │
╰────────────────╨────────╯
```

As an image:

![Table](./images/table-sample.png)

## Exports

The module exports `Table` by name and as the default export.
