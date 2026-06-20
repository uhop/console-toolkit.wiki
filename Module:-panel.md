The [panel.js](https://github.com/uhop/console-toolkit/blob/main/src/panel.js) module provides
the `Panel` class — a 2D array of cells, each representing one screen position.
A cell is either `null` (empty) or an object with `symbol` and `state` properties.
See [Concepts](./Concepts#panel).

`Panel` interoperates with [Box](./Module:-box) and [strings](./Package:-strings) — all three convert between each other.

# `panel.js`

```js
import Panel from 'console-toolkit/panel.js';
```

## Class `Panel`

```js
import Panel from 'console-toolkit/panel.js';
import Box from 'console-toolkit/box.js';
import style from 'console-toolkit/style.js';

const panel = new Panel(7, 5),
  box = Box.make('one\ntwo\nthree', {align: 'center'}),
  errorStyle = style.bold.bright.yellow.bg.red;

panel.put(1, 1, box).fillState({state: errorStyle});
for (const line of panel.toStrings()) console.log(line);
```

The most feature-rich of the three text containers. Members:

| Name                                                       | Return  | Description                                                                                           |
| ---------------------------------------------------------- | ------- | ----------------------------------------------------------------------------------------------------- |
| `constructor(width, height)`                               | `Panel` | Creates a new `Panel` object with empty cells.                                                        |
| `Panel.make(s, options)`                                   | `Panel` | Creates a `Panel` from various input types (Panel, Box, string, function, etc.).                      |
| `width`                                                    | number  | The width of the panel.                                                                               |
| `height`                                                   | number  | The height of the panel.                                                                              |
| `box`                                                      | array   | The 2D array of cells.                                                                                |
| `toStrings({emptySymbol = ' ', emptyState = RESET_STATE})` | strings | Returns the panel as an array of strings. Empty cells are filled with `emptySymbol` and `emptyState`. |
| `toBox({emptySymbol = ' ', emptyState = RESET_STATE})`     | `Box`   | Returns the panel as a `Box` object. Empty cells are filled with `emptySymbol` and `emptyState`.      |
| `extract(x, y, width, height)`                             | `Panel` | Extracts a sub-panel from the panel.                                                                  |
| `clone()`                                                  | `Panel` | Returns a copy of the panel.                                                                          |
| `toPanel()`                                                | `Panel` | An alias for `clone()`.                                                                               |
| `copyFrom(x, y, width, height, panel, x1 = 0, y1 = 0)`     | `this`  | Copies a `width`×`height` region from `panel` at `(x1, y1)` into this panel at `(x, y)`.              |
| `put(x, y, box, {emptySymbol = '\x07'} = {})`              | `this`  | Puts `box` at `x` and `y` treating `emptySymbol` as an empty cell.                                    |

The methods that work on the cell level:

| Name                                                                                                 | Return | Description                                                                                                                                       |
| ---------------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `applyFn(x, y, width, height, fn, options)`                                                          | `this` | Applies `fn` to every cell in the given rectangle in the panel.                                                                                   |
| `applyFn(fn)`                                                                                        | `this` | Applies `fn` to every cell in the panel.                                                                                                          |
| `fill(x, y, width, height, symbol, state = {}, options)`                                             | `this` | Fills the given rectangle in the panel with `symbol` and `state` properties.                                                                      |
| `fill(symbol, state = {})`                                                                           | `this` | Fills the panel with `symbol` and `state` properties.                                                                                             |
| `fillState(x, y, width, height, {emptySymbol = ' ', state = ''})`                                    | `this` | Fills the given rectangle in the panel with the `state` property using `emptySymbol` for empty cells.                                             |
| `fillState({emptySymbol = ' ', state = ''})`                                                         | `this` | Fills the panel with the `state` property using `emptySymbol` for empty cells.                                                                    |
| `fillNonEmptyState(x, y, width, height, {state = ''})`                                               | `this` | Fills the given rectangle of non-empty cells in the panel with the `state` property.                                                              |
| `fillNonEmptyState({state = ''})`                                                                    | `this` | Fills the non-empty cells in the panel with the `state` property.                                                                                 |
| `combineStateBefore(x, y, width, height, {state = {}, emptySymbol = ' ', emptyState = RESET_STATE})` | `this` | Combines the state of the cells in the given rectangle with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`. |
| `combineStateBefore({state = {}, emptySymbol = ' ', emptyState = RESET_STATE})`                      | `this` | Combines the state of the cells in the panel with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`.           |
| `combineStateAfter(x, y, width, height, {state = {}, emptySymbol = ' ', emptyState = RESET_STATE})`  | `this` | Combines the state of the cells in the given rectangle with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`. |
| `combineStateAfter({state = {}, emptySymbol = ' ', emptyState = RESET_STATE})`                       | `this` | Combines the state of the cells in the panel with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`.           |
| `combineState(...args)`                                                                              | `this` | An alias for `combineStateAfter()`.                                                                                                               |
| `clear(x, y, width, height, options)`                                                                | `this` | Clears the given rectangle in the panel making cells empty.                                                                                       |
| `clear()`                                                                                            | `this` | Clears the panel making cells empty.                                                                                                              |

The padding methods:

| Name                 | Return | Description                                                              |
| -------------------- | ------ | ------------------------------------------------------------------------ |
| `padLeft(n)`         | `this` | Pads the left side of the panel with `n` empty cells.                    |
| `padRight(n)`        | `this` | Pads the right side of the panel with `n` empty cells.                   |
| `padLeftRight(n, m)` | `this` | Pads the left and right sides of the panel with `n` and `m` empty cells. |
| `padTop(n)`          | `this` | Pads the top side of the panel with `n` empty rows.                      |
| `padBottom(n)`       | `this` | Pads the bottom side of the panel with `n` empty rows.                   |
| `padTopBottom(n, m)` | `this` | Pads the top and bottom sides of the panel with `n` and `m` empty rows.  |
| `pad(t, r, b, l)`    | `this` | Pads the panel with `t`, `r`, `b`, and `l` empty rows/cells.             |

The removing/inserting and resizing methods:

| Name                                                                     | Return | Description                                |
| ------------------------------------------------------------------------ | ------ | ------------------------------------------ |
| `removeColumns(x, n)`                                                    | `this` | Removes `n` columns starting at `x`.       |
| `removeRows(y, n)`                                                       | `this` | Removes `n` rows starting at `y`.          |
| `insertColumns(x, n)`                                                    | `this` | Inserts `n` empty columns starting at `x`. |
| `insertRows(y, n)`                                                       | `this` | Inserts `n` empty rows starting at `y`.    |
| `resizeH(newWidth, align = 'right')`                                     | `this` | Resizes the panel horizontally.            |
| `resizeV(newHeight, align = 'bottom')`                                   | `this` | Resizes the panel vertically.              |
| `resize(newWidth, newHeight, horizontal = 'right', vertical = 'bottom')` | `this` | Resizes the panel.                         |

The stacking methods:

| Name                                 | Return | Description                              |
| ------------------------------------ | ------ | ---------------------------------------- |
| `addBottom(panel, {align = 'left'})` | `this` | Adds `panel` to the bottom of the panel. |
| `addRight(panel, {align = 'top'})`   | `this` | Adds `panel` to the right of the panel.  |

The geometric transformation methods:

| Name            | Return  | Description                                                 |
| --------------- | ------- | ----------------------------------------------------------- |
| `transpose()`   | `Panel` | Transposes the panel. Reflects it across the main diagonal. |
| `rotateRight()` | `Panel` | Rotates the panel 90 degrees to the right.                  |
| `rotateLeft()`  | `Panel` | Rotates the panel 90 degrees to the left.                   |
| `flipH()`       | `this`  | Flips the panel horizontally.                               |
| `flipV()`       | `this`  | Flips the panel vertically.                                 |

### Notes on APIs and semantics

An empty cell is represented by `null`. They are used when a `Panel` object is created,
when it is padded, when it is cleared, and when rows or columns are inserted. When a panel
is converted to a `Box` or strings, the API takes a symbol and a state, which are used
when rendering empty cells. Usually the symbol is space (` `) and the state is `RESET_STATE`.

Non-empty cells are `{symbol, state}` objects. `symbol` is a string that renders as a single
character — it cannot include ANSI escape sequences but can be any Unicode character.
`state` is an object like `RESET_STATE`. See [state](./Package:-ansi#state) for details.

`constructor()` creates a new `Panel` object with the given width and height filled with empty cells.

`put(x, y, box, emptySymbol = '\x07')` inserts a text box at the given position. SGR sequences
in the strings are correctly interpreted. `emptySymbol` defines which character maps to an empty cell
(default: `BELL`, ASCII 7 — also exported as the named constant `EMPTY_CELL_SENTINEL` from
`console-toolkit/panel.js`).

`applyFn(x, y, width, height, fn, options)` applies `fn` to every cell in the given rectangle.
It is the foundation for all other cell-level methods. `fn(x, y, cell)` receives the cell position
and object; it returns a new cell or `undefined`. `options` is passed to `size()` of
[strings/split.js](Package:-strings.md) for character width calculation. Other `applyFn()`-based
methods accept the same `options`.

`combineStateAfter()` and `combineStateBefore()` merge the `state` with each cell's state in the
given rectangle. Empty cells use `emptySymbol` and `emptyState`. The order matters:

```js
import {Colors, Commands, getColor} from 'console-toolkit/ansi/colors.js';
import {combineStates} from 'console-toolkit/ansi/sgr-state.js';

const state1 = {bold: null, foreground: getColor(Colors.RED)};
const state2 = {bold: Commands.BOLD, background: getColor(Colors.GREEN)};

const before = combineStates(state1, state2);
// {bold: Commands.BOLD, foreground: getColor(Colors.RED), background: getColor(Colors.GREEN)}

const after = combineStates(state2, state1);
// {bold: null, background: getColor(Colors.GREEN), foreground: getColor(Colors.RED)}
```

Use "before" to set defaults and "after" to override existing properties.

`addRight()` and `addBottom()` stack the `panel` argument onto the current panel. If sizes differ,
the smaller panel is padded with empty cells.

`transpose()` rotates the panel around the main diagonal. A 3×4 panel becomes 4×3:

```js
import Panel from 'console-toolkit/panel.js';

const panel = new Panel(3, 4);
// ...
const transposed = panel.transpose();

panel.width === transposed.height;
panel.height === transposed.width;

t.deepEqual(panel.box[0][0], transposed.box[0][0]);
t.deepEqual(panel.box[3][2], transposed.box[2][3]);

t.deepEqual(panel.box[0][2], transposed.box[2][0]);
t.deepEqual(panel.box[3][0], transposed.box[0][3]);
```

`rotateRight()` and `rotateLeft()` rotate 90° clockwise and counter-clockwise.
Like `transpose()`, they produce a new panel with swapped dimensions.

## Function `toPanel()`

`toPanel()` is an alias for `Panel.make()`.

## Exports

The `Panel` class is exported by name and as the default export. `toPanel()` is exported by name.
