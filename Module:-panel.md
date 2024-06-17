The [panel.js](https://github.com/uhop/console-painter/blob/master/src/panel.js) module provides
a `Panel` class, which is a 2D array of cells corresponding to characters (one position) on the screen.
Each cell can be empty (`null`), or an object with `symbol` and `state` properties.
See [Concepts](./Concepts#panel).

The `Panel` class works closely with the [Box](./Module:-box) class and
[strings](./Module:-strings). All three can be easily converted between each other.

# `panel.js`

```js
import Panel from 'console-painter/panel.js';
```

This module defines the `Panel` class.

## Class `Panel`

```js
import Panel from 'console-painter/panel.js';
import Box from 'console-painter/box.js';
import style from 'console-painter/style.js';

const panel = new Panel(7, 5),
  box = Box.make('one\ntwo\nthree', {align: 'center'}),
  errorStyle = style.bold.bright.yellow.bg.red;

panel.put(1, 1, box).fillState({state: errorStyle});
for (const line of panel.toStrings()) console.log(line);
```

This is the most elaborate text container out of three. It provides the following members:

| Name | Return | Description |
|------|--------|-------------|
| `constructor(width, height)` | `Panel` | Creates a new `Panel` object with empty cells. |
| `width` | number | The width of the panel. |
| `height` | number | The height of the panel. |
| `toStrings({emptySymbol = ' ', emptyState = RESET_STATE})` | strings | Returns the panel as an array of strings. Empty cells are filled with `emptySymbol` and `emptyState`. |
| `toBox({emptySymbol = ' ', emptyState = RESET_STATE})` | `Box` | Returns the panel as a `Box` object. Empty cells are filled with `emptySymbol` and `emptyState`. |
| `extract(x, y, width, height)` | `Panel` | Extracts a sub-panel from the panel. |
| `clone()` | `Panel` | Returns a copy of the panel. |
| `toPanel()` | `Panel` | An alias for `clone()`. |
| `copyFrom(x, y, width, height, panel, x1 = 0, y1 = 0)` | `this` | Copies the contents of the panel from the specified rectangle to `panel` at `x1` and `y1`. |
| `put(x, y, box, emptySymbol = '\x07')` | `this` | Puts `box` at `x` and `y` treating `emptySymbol` as an empty cell. |

The methods that work on the cell level:

| Name | Return | Description |
|------|--------|-------------|
| `applyFn(x, y, width, height, fn)` | `this` | Applies `fn` to every cell in the given rectangle in the panel. |
| `applyFn(fn)` | `this` | Applies `fn` to every cell in the panel. |
| `fill(x, y, width, height, symbol, state = {})` | `this` | Fills the given rectangle in the panel with `symbol` and `state` properties. |
| `fill(symbol, state = {})` | `this` | Fills the panel with `symbol` and `state` properties. |
| `fillState(x, y, width, height, {symbol = ' ', state = ''})` | `this` | Fills the given rectangle in the panel with `symbol` and `state` properties. |
| `fillState({symbol = ' ', state = ''})` | `this` | Fills the panel with `symbol` and `state` properties. |
| `fillNonEmptyState(x, y, width, height, {state = ''})` | `this` | Fills the given rectangle of non-empty cells in the panel with the `state` property. |
| `fillNonEmptyState({state = ''})` | `this` | Fills the non-empty cells in the panel with the `state` property. |
| `combineStateBefore(x, y, width, height, {state = {}, emptySymbol = ' ', emptyState = RESET_STATE})` | `this` | Combines the state of the cells in the given rectangle with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`. |
| `combineStateBefore({state = {}, emptySymbol = ' ', emptyState = RESET_STATE})` | `this` | Combines the state of the cells in the panel with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`. |
| `combineStateAfter(x, y, width, height, {state = {}, emptySymbol = ' ', emptyState = RESET_STATE})` | `this` | Combines the state of the cells in the given rectangle with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`. |
| `combineStateAfter({state = {}, emptySymbol = ' ', emptyState = RESET_STATE})` | `this` | Combines the state of the cells in the panel with the `state` property. Empty cells are assumed to have `emptySymbol` and `emptyState`. |
| `combineState(...args)` | `this` | An alias for `combineStateAfter()`. |
| `clear(x, y, width, height)` | `this` | Clears the given rectangle in the panel making cells empty. |
| `clear()` | `this` | Clears the panel making cells empty. |

The padding methods:

| Name | Return | Description |
|------|--------|-------------|
| `padLeft(n)` | `this` | Pads the left side of the panel with `n` empty cells. |
| `padRight(n)` | `this` | Pads the right side of the panel with `n` empty cells. |
| `padLeftRight(n, m)` | `this` | Pads the left and right side of the panel with `n` and `m` empty cells. |
| `padTop(n)` | `this` | Pads the top side of the panel with `n` empty rows. |
| `padBottom(n)` | `this` | Pads the bottom side of the panel with `n` empty rows. |
| `padTopBottom(n, m)` | `this` | Pads the top and bottom side of the panel with `n` and `m` empty rows. |
| `pad(t, r, b, l)` | `this` | Pads the panel with `t`, `r`, `b`, and `l` empty rows/cells. |

The removing/inserting and resizing methods:

| Name | Return | Description |
|------|--------|-------------|
| `removeColumns(x, n)` | `this` | Removes `n` columns starting at `x`. |
| `removeRows(y, n)` | `this` | Removes `n` rows starting at `y`. |
| `insertColumns(x, n)` | `this` | Inserts `n` empty columns starting at `x`. |
| `insertRows(y, n)` | `this` | Inserts `n` empty rows starting at `y`. |
| `resizeH(newWidth, align = 'right')` | `this` | Resizes the panel horizontally. |
| `resizeV(newHeight, align = 'bottom')` | `this` | Resizes the panel vertically. |
| `resize(newWidth, newHeight, horizontal = 'right', vertical = 'bottom')` | `this` | Resizes the panel. |

The stacking methods:

| Name | Return | Description |
|------|--------|-------------|
| `addBottom(panel, {align = 'left'})` | `this` | Adds `panel` to the bottom of the panel. |
| `addRight(panel, {align = 'top'})` | `this` | Adds `panel` to the right of the panel. |

The geometric transformation methods:

| Name | Return | Description |
|------|--------|-------------|
| `transpose()` | `Panel` | Transposes the panel. It rotates it around the main axis. |
| `rotateRight()` | `Panel` | Rotates the panel 90 degrees to the right. |
| `rotateLeft()` | `Panel` | Rotates the panel 90 degrees to the left. |
| `flipH()` | `this` | Flips the panel horizontally. |
| `flipV()` | `this` | Flips the panel vertically. |
