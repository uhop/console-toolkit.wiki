The `plot` package implements a bitmap canvas: a 2D array of on/off bits.
It contrasts with the vector-based [turtle](./Package:-turtle) package.

# `plot/index.js` AKA `plot`

The main entry point: [plot/index.js](https://github.com/uhop/console-toolkit/blob/main/src/plot/index.js).
Re-exports and augments:

- Exports the `Bitmap` class from `plot/bitmap.js` by name and as the default export.
- Augments `Bitmap` with `line()` method from `plot/draw-line.js`.
- Augments `Bitmap` with `rect()` method from `plot/draw-rect.js`.
- Augments `Bitmap` with `toQuads()` method from `plot/to-quads.js`.
- Augments `Bitmap` with `toStrings()` method.
- Exports `drawLine()`, `drawRect()`, and `toQuads()` functions.

If you don't need the whole package, you can import individual files.

```js
import Bitmap from 'console-toolkit/plot/bitmap.js';

// extract from https://github.com/uhop/console-toolkit/blob/main/tests/test-plot.js

const bmp = new Bitmap(27, 14)
  .rect(2, 1, 24, 12)
  .rect(4, 2, 22, 11, 0)
  .rect(6, 3, 20, 10)
  .rect(8, 4, 18, 9, 0)
  .rect(10, 5, 16, 8)
  .rect(12, 6, 14, 7, 0);

for (const line of bmp.toQuads().box) console.log(line);
```

It produces:

```text
 ▄▄▄▄▄▄▄▄▄▄▄▖
 █ ▄▄▄▄▄▄▄▖▐▌
 █ █ ▄▄▄▖▐▌▐▌
 █ █ █ ▐▌▐▌▐▌
 █ █ ▀▀▀▘▐▌▐▌
 █ ▀▀▀▀▀▀▀▘▐▌
 ▀▀▀▀▀▀▀▀▀▀▀▘
```

# `plot/bitmap.js`

[plot/bitmap.js](https://github.com/uhop/console-toolkit/blob/main/src/plot/bitmap.js)
is the core of the `plot` package. It stores the bitmap as an array of integers,
each representing a block (by default 25 bits for a 5×5 block).

## Class `Bitmap`

Members:

| Name                                                          | Return type | Description                                                        |
| ------------------------------------------------------------- | ----------- | ------------------------------------------------------------------ |
| `constructor(width, height, blockWidth = 5, blockHeight = 5)` | `Bitmap`    | Creates a new `Bitmap` instance (all bits are off).                |
| `width`                                                       | `number`    | The width of the bitmap.                                           |
| `height`                                                      | `number`    | The height of the bitmap.                                          |
| `blockWidth`                                                  | `number`    | The width of each block in the bitmap.                             |
| `blockHeight`                                                 | `number`    | The height of each block in the bitmap.                            |
| `getBit(x, y)`                                                | `number`    | Gets the bit at the specified position as a truthy/falsy value.    |
| `setBit(x, y, value = 1)`                                     | `this`      | Sets the bit at the specified position. See `value` details below. |
| `set(x, y, value)`                                            | `this`      | An alias for `setBit(x, y, value)`.                                |
| `clear(value)`                                                | `this`      | Sets all bits to the specified value.                              |
| `toBox(one = fullBlock, zero = ' ')`                          | `Box`       | Returns a bitmap as a box.                                         |

`blockWidth * blockHeight` must be less than 32 (JavaScript bitwise operator limit).
Both default to 5.

`setBit()` supports the following values:

- `0` &mdash; sets the bit to off.
- `> 0` &mdash; sets the bit to on.
- `< 0` &mdash; inverts the bit.

`clear(value)` supports zero and non-zero values to set all bits to off and on respectively.

`toBox()` returns a `Box` with `one` (default: `█`) for on bits and `zero` (default: space) for off bits.

Note: a character is roughly 2:1 (height:width), not square. Consider using `plot/to-quads.js`
for 4 pixels per character.

## Exports

The `Bitmap` class is exported by name and as the default export.

# `plot/draw-line.js`

[plot/draw-line.js](https://github.com/uhop/console-toolkit/blob/main/src/plot/draw-line.js)
draws lines on a bitmap.

## Function `drawLine()`

`drawLine(bmp, x0, y0, x1, y1, value = 1)` draws a line from `(x0, y0)` to `(x1, y1)` using
[Bresenham's algorithm](https://en.wikipedia.org/wiki/Bresenham%27s_line_algorithm).
See `setBit()` above for `value` semantics.

## Exports

The `drawLine()` function is exported by name and as the default export.

# `plot/draw-rect.js`

[plot/draw-rect.js](https://github.com/uhop/console-toolkit/blob/main/src/plot/draw-rect.js)
draws rectangles on a bitmap.

## Function `drawRect()`

`drawRect(bmp, x0, y0, x1, y1, value = 1)` draws a rectangle from `(x0, y0)` to `(x1, y1)`.
See `setBit()` above for `value` semantics.

## Exports

The `drawRect()` function is exported by name and as the default export.

# `plot/to-quads.js`

[plot/to-quads.js](https://github.com/uhop/console-toolkit/blob/main/src/plot/to-quads.js)
converts a bitmap to a `Box` using Unicode quadrant symbols.

## Function `toQuads()`

`toQuads(bmp)` packs four pixels per character using quadrant symbols, halving both dimensions.
See the example above.

## Exports

The `toQuads()` function is exported by name and as the default export.
