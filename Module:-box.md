The [box.js](https://github.com/uhop/console-toolkit/blob/main/src/box.js) module provides
the `Box` class — a wrapper around an array of equal-width strings. See [Concepts](./Concepts#box)
for background and [strings.js](./Package:-strings) for the underlying `strings` type.

# `box.js`

```js
import Box from '../box.js';
```

## Class `Box`

Members:

| Name                                                  | Return  | Description                                                       |
| ----------------------------------------------------- | ------- | ----------------------------------------------------------------- |
| `constructor(s, normalized)`                          | `Box`   | Creates a new `Box` object.                                       |
| `box`                                                 | strings | The wrapped array of strings.                                     |
| `width`                                               | number  | The width of the box.                                             |
| `height`                                              | number  | The height of the box.                                            |
| `toStrings()`                                         | strings | Returns `box` &mdash; the wrapped array of strings.               |
| `clone()`                                             | `Box`   | Clones the `Box` object.                                          |
| `toBox()`                                             | `Box`   | An alias of `clone()`.                                            |
| `clip(width, options)`                                | `Box`   | Returns a new object with strings clipped to `width`.             |
| `removeRows(y, n)`                                    | `Box`   | Returns a new object with rows removed: `n` rows starting at `y`. |
| `addBottom(box, {symbol = ' ', align = 'left'} = {})` | `Box`   | Returns a new object with `box` added at the bottom.              |
| `addRight(box, {symbol = ' ', align = 'top'} = {})`   | `Box`   | Returns a new object with `box` added at the right.               |
| `flipV()`                                             | `Box`   | Returns a new object with strings flipped vertically.             |

`constructor()` takes an array of strings. If `normalized` is `true`, the strings are assumed to be
equal-width and the array is used directly. If the argument is a `Box`, it is copied.
Otherwise, the `Box.make()` algorithm is used (see below).

`box` is the only property of the `Box` object. It is an array of strings of equal length.
All `strings`-related functions can be used with it:

```js
const text = new Box(strings);
for (const line of text.box) console.log(line);
```

`width` is the length of the first string; `height` is the number of strings.
If `height` is 0, `width` is 0.

`toStrings()` returns `box`, enabling conversion via the [strings.js](./Package:-strings) `toStrings()` function.

`clone()` and `toBox()` create a copy of a box.

`clip()` clips strings to a given width. Internally it just applies `clip()` of the
[strings.js](./Package:-strings) module. See there for more information on arguments.
Unlike `clip()` of strings, it defaults `preserveState` to `true`, so a style cut off in one line does
not carry over to the next line. Pass `{preserveState: false}` to keep only the clipped prefix.

`addBottom()` and `addRight()` stack boxes vertically and horizontally. If boxes differ in size,
the narrower/shorter one is padded with `symbol` according to `align`. For example, stacking a 2×2 box
above a 1×3 box with `align: 'left'` produces a 3×3 box — the 2×2 box is padded on the right.

The padding methods:

| Name                                      | Return | Description                                             |
| ----------------------------------------- | ------ | ------------------------------------------------------- |
| `padLeftRight(left, right, symbol = ' ')` | `Box`  | Returns a new object with padded strings horizontally.  |
| `padTopBottom(top, bottom, symbol = ' ')` | `Box`  | Returns a new object with padded strings vertically.    |
| `padLeft(n, symbol = ' ')`                | `Box`  | Returns a new object with padded strings on the left.   |
| `padRight(n, symbol = ' ')`               | `Box`  | Returns a new object with padded strings on the right.  |
| `padTop(n, symbol = ' ')`                 | `Box`  | Returns a new object with padded strings on the top.    |
| `padBottom(n, symbol = ' ')`              | `Box`  | Returns a new object with padded strings on the bottom. |
| `pad(t, r, b, l, symbol = ' ')`           | `Box`  | Returns a new object with padded strings.               |

The padding methods pad strings with `symbol` on specified sides.

`padLeftRight()` is more efficient than applying `padLeft()` and `padRight()` sequentially.

`padTopBottom()` is more efficient than applying `padTop()` and `padBottom()` sequentially.

`pad()` can apply padding on all sides at once. It is more efficient than applying individual padding methods. It is modeled after the CSS padding algorithm:

- `pad(t)` is equal to `pad(t, t, t, t)`
- `pad(t, r)` is equal to `pad(t, r, t, r)`
- `pad(t, r, b)` is equal to `pad(t, r, b, r)`
- `pad(t, r, b, l)` uses given values for top, right, bottom, and left padding respectively.

`Box` defines the following static methods:

| Name                                          | Return | Description                                                                |
| --------------------------------------------- | ------ | -------------------------------------------------------------------------- |
| `Box.make(s, {symbol = ' ', align = 'left'})` | `Box`  | Returns a new `Box` object made out of `s`.                                |
| `Box.makeBlank(width, height, symbol = ' ')`  | `Box`  | Returns a new `Box` object with `width` and `height` filled with `symbol`. |

`Box.make()` converts its argument to a `Box`. The algorithm is similar to `toStrings()` in `strings.js`:

- A function &mdash; calls it with no arguments and reapplies `Box.make()` to its result.
  - A function could return a function, but `Box.make()` restricts the recursion to 10 invocations.
- An instance of `Box` &mdash; calls `clone()` on it and returns the result.
- An object with the `toBox()` method &mdash; calls `toBox()` on it and returns the result.
- An object with the `toPanel()` method &mdash; calls `toPanel()` on it, then `toBox()` on the result.
- Anything else &mdash; passes it through `toStrings()`.

At this point it has an array of strings:

- It finds the longest string.
- Shorter strings are aligned and padded to that length.
- Alignment values:
  - `left` or `l` &mdash; push strings to the left and pad with `symbol` on the right
  - `right` or `r` &mdash; push strings to the right and pad with `symbol` on the left
  - anything else &mdash; center strings and pad on both sides

The resulting strings are used as the normalized `box` value of a new `Box` object.

Like `strings`, a `Box` can represent an N×M rectangle (N, M ≥ 0), including N×0 and 0×0, but not 0×M.

## Function `toBox()`

`toBox()` is an alias of `Box.make()`. It is used to convert its argument to a `Box` object.

## Exports

The `Box` class is exported by name and it is also the default export. `toBox()` is exported by name.
