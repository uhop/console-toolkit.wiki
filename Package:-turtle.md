The `turtle` package implements [Turtle graphics](https://en.wikipedia.org/wiki/Turtle_graphics) for generating line-based vector images.

# `turtle/index.js` AKA `turtle`

The main entry point: [turtle/index.js](https://github.com/uhop/console-toolkit/blob/main/src/turtle/index.js). Re-exports:

- `turtle/turtle.js` defines the `Turtle` class, which is exposed by name and as the default export.
- `turtle/draw-unicode.js` defines the `draw()` function, which is exposed by name.
  - The `Turtle` class is augmented with `toBox()` and `toStrings()` methods based on the `draw()` function.

See below for details.

# `turtle/turtle.js`

[turtle/turtle.js](https://github.com/uhop/console-toolkit/blob/main/src/turtle/turtle.js)
defines the main class.

## Class `Turtle`

The following static members are used to specify a direction:

| Name    | Alias   | Value |
| ------- | ------- | ----- |
| `RIGHT` | `EAST`  | 0     |
| `DOWN`  | `SOUTH` | 1     |
| `LEFT`  | `WEST`  | 2     |
| `UP`    | `NORTH` | 3     |

These values are used in the `Turtle` methods.

Properties:

| Name        | Type                     | Description                                                                             |
| ----------- | ------------------------ | --------------------------------------------------------------------------------------- |
| `width`     | number                   | The width of the canvas.                                                                |
| `height`    | number                   | The height of the canvas.                                                               |
| `direction` | number                   | The current direction.                                                                  |
| `position`  | `{x: number, y: number}` | The current position.                                                                   |
| `theme`     | number or string         | The current sub-theme for a line.                                                       |
| `stack`     | array                    | The stack used by `save()` and `restore()`. Stores `direction`, `position` and `theme`. |

See the definition of a theme with sub-themes in [Package: themes](./Package:-themes).

Methods:

| Name                                    | Return   | Description                                                        |
| --------------------------------------- | -------- | ------------------------------------------------------------------ |
| `constructor(width, height, theme = 1)` | `Turtle` | Creates a new `Turtle` of given width and height with empty cells. |
| `reset()`                               | `this`   | Resets the `position` to `{x: 0, y: 0}`.                           |
| `set(x, y)`                             | `this`   | Sets the `position` to `{x, y}`.                                   |
| `setX(x)`                               | `this`   | Sets the `x` coordinate of the `position`.                         |
| `setY(y)`                               | `this`   | Sets the `y` coordinate of the `position`.                         |
| `add(dx, dy)`                           | `this`   | Adds `dx` and `dy` to the `position`.                              |
| `addX(dx)`                              | `this`   | Adds `dx` to the `x` coordinate of the `position`.                 |
| `addY(dy)`                              | `this`   | Adds `dy` to the `y` coordinate of the `position`.                 |
| `setTheme(theme)`                       | `this`   | Sets the `theme`.                                                  |
| `setDirection(direction)`               | `this`   | Sets the `direction`.                                              |
| `setUp()`                               | `this`   | Sets the `direction` to `Turtle.UP`.                               |
| `setDown()`                             | `this`   | Sets the `direction` to `Turtle.DOWN`.                             |
| `setLeft()`                             | `this`   | Sets the `direction` to `Turtle.LEFT`.                             |
| `setRight()`                            | `this`   | Sets the `direction` to `Turtle.RIGHT`.                            |
| `left()`                                | `this`   | Turns left by 90 degrees.                                          |
| `right()`                               | `this`   | Turns right by 90 degrees.                                         |
| `save()`                                | `this`   | Saves the current state in the `stack`.                            |
| `restore()`                             | `this`   | Restores the last state from the `stack`.                          |
| `move(direction, distance)`             | `this`   | Moves in the given `direction` by `distance` drawing a line.       |
| `moveUp(distance)`                      | `this`   | Moves up by `distance` drawing a line.                             |
| `moveDown(distance)`                    | `this`   | Moves down by `distance` drawing a line.                           |
| `moveLeft(distance)`                    | `this`   | Moves left by `distance` drawing a line.                           |
| `moveRight(distance)`                   | `this`   | Moves right by `distance` drawing a line.                          |
| `forward(distance)`                     | `this`   | Moves in the current `direction` by `distance` drawing a line.     |
| `backward(distance)`                    | `this`   | Moves in the opposite direction by `distance` drawing a line.      |
| `markHalf(direction)`                   | `this`   | Draws a half-line in the given `direction`.                        |
| `markHalfUp()`                          | `this`   | Draws a half-line up.                                              |
| `markHalfDown()`                        | `this`   | Draws a half-line down.                                            |
| `markHalfLeft()`                        | `this`   | Draws a half-line left.                                            |
| `markHalfRight()`                       | `this`   | Draws a half-line right.                                           |
| `markHalfForward()`                     | `this`   | Draws a half-line in the current `direction`.                      |
| `markHalfBackward()`                    | `this`   | Draws a half-line in the opposite direction.                       |

Aliases for various programming styles:

| Name              | Alias of          |
| ----------------- | ----------------- |
| `home()`          | `reset()`         |
| `goto()`          | `set()`           |
| `setPos()`        | `set()`           |
| `setPosition()`   | `set()`           |
| `advance()`       | `add()`           |
| `lt()`            | `left()`          |
| `rt()`            | `right()`         |
| `fd()`            | `forward()`       |
| `fwd()`           | `forward()`       |
| `bk()`            | `backward()`      |
| `bwd()`           | `backward()`      |
| `back()`          | `backward()`      |
| `setPen()`        | `setTheme()`      |
| `setWidth()`      | `setTheme()`      |
| `setDir()`        | `setDirection()`  |
| `setNorth()`      | `setUp()`         |
| `setSouth()`      | `setDown()`       |
| `setWest()`       | `setLeft()`       |
| `setEast()`       | `setRight()`      |
| `moveNorth()`     | `moveUp()`        |
| `moveSouth()`     | `moveDown()`      |
| `moveWest()`      | `moveLeft()`      |
| `moveEast()`      | `moveRight()`     |
| `markHalfNorth()` | `markHalfUp()`    |
| `markHalfSouth()` | `markHalfDown()`  |
| `markHalfWest()`  | `markHalfLeft()`  |
| `markHalfEast()`  | `markHalfRight()` |

### Notes on methods

`Turtle` works on a canvas defined by `constructor()`. Each cell is either `null` (empty) or
`{t, r, b, l}` where each property indicates whether a line passes through that wall
(top, right, bottom, left). A truthy value is a sub-theme id (usually `1` or `2`).

`constructor()` creates an empty canvas and positions the turtle at the origin `{x: 0, y: 0}`.

Instead of `penUp()`/`penDown()`, this implementation uses `setXXX()` (move without drawing)
and `moveXXX()` (move and draw).

The `distance` argument is inclusive and can be positive or negative.

`markHalfXXX()` draws a half-line in the current `position` in the given `direction`.

For example, the following code:

```js
// excerpt from tests/manual/test_turtle-1.js:
const turtle = new Turtle(5, 1).markHalfDown().forward(2).markHalfUp().forward(2).markHalfDown(),
  branch = drawLineArt(turtle, lineTheme),
  panel = new Panel(7, 5)
    .put(2, 1, branch)
    .put(4, 0, '2')
    .put(2, 2, '4')
    .put(6, 2, '5')
    .put(0, 3, branch)
    .put(0, 4, '1')
    .put(4, 4, '3');
draw(panel);
```

It produces this output:

```text
    2
  ╭─┴─╮
  4   5
╭─┴─╮
1   3
```

## Exports

The `Turtle` class is exposed by name and as the default export.

# `turtle/draw-line-art.js`

[turtle/draw-line-art.js](https://github.com/uhop/console-toolkit/blob/main/src/turtle/draw-line-art.js)
renders a turtle drawing using a line theme.

## Function `draw()`

`draw(turtle, lineTheme, {ignore = ' '})` renders the turtle drawing using a line theme.
Empty cells and impossible configurations are drawn as `ignore`.
Returns a `Box` the same size as the turtle's canvas.

## Exports

The `draw()` function is exposed by name and as the default export.

# `turtle/draw-unicode.js`

[turtle/draw-unicode.js](https://github.com/uhop/console-toolkit/blob/main/src/turtle/draw-unicode.js)
renders a turtle drawing using Unicode line characters. Unlike `turtle/draw-line-art.js`,
it doesn't support line themes but can render "impossible" configurations for table drawings.

## Function `draw()`

`draw(turtle, {ignore = ' ', useArcs = false})` renders using Unicode line characters.
Theme `1` uses thin lines; `2` uses thick lines. Empty cells are rendered as `ignore`.

If `useArcs` is truthy, 90° sharp angles are replaced with arcs (thin lines only).
Returns a `Box` the same size as the turtle's canvas.

## Exports

The `draw()` function is exposed by name and as the default export.
