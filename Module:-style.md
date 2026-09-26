The [style.js](https://github.com/uhop/console-toolkit/blob/main/src/style.js) module
provides a user-friendly way to style output, built on [ansi/sgr-state.js](./Package:-ansi#ansisgr-statejs).

Define styles with a chainable API and apply them directly or via tagged template literals.

```js
import {style, s} from 'console-toolkit/style.js';

console.log(style.bold.text('Hello, world!'));

const warn = style.bold.bright.yellow.bg.dark.blue,
  error = warn.bg.red;

console.log(warn.text('Warning!'), error.text('Error!'));

console.log(s`Hello, ${warn}world!`);

console.log(s`{{bold}}Hello, {{save.blue}}world{{restore}}!{{reset.all}}`);
```

# `style.js`

## Class `Style`

The `Style` class provides a chainable API for defining SGR states. SGR commands from
[ansi/sgr.js](./Package:-ansi#ansisgrjs) are exposed as camelCase getters and methods
(e.g., `RESET_ALL` → `resetAll`, `BOLD` → `bold`). Color names, custom color helpers,
and namespaces are also provided.

All style objects are frozen with `Object.freeze()`, so they can be saved and reused freely, and
writing to one throws a `TypeError`. A subclass of `Style` isn't frozen, so it can set its own
fields.

The following namespaces are defined:

- Color-only namespaces:
  - `fg` - foreground colors. Example: `fg.red`.
  - `bg` - background colors. Example: `bg.red`.
  - `bright` - bright colors. Example: `bright.red`.
  - `dark` - dark colors. Example: `dark.red`.
- Extended color namespaces:
  - `colorDecoration` - colors to decorate underlines. Example: `colorDecoration.red` or
    `decoration.red` (using an alias).
- Reset commands namespace:
  - `reset` - reset other SGR commands. Example: `reset.all`, `reset.bold`.

Namespaces affect only the next command. For example, `fg.red` changes the foreground to red,
but subsequent commands apply directly to the style itself.

### Extended color namespace

The extended color namespace defines these color helpers:

- Standard colors:
  - `black`, `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`, `white`, `default`.
  - The actual rendering of the above colors depends on whether the `bright` or `dark` namespace
    is active.
- Bright colors:
  - `brightBlack`, `brightRed`, `brightGreen`, `brightYellow`, `brightBlue`, `brightMagenta`, `brightCyan`, `brightWhite`.
  - These colors are always bright regardless of the current namespace.
- Dark colors:
  - `darkBlack`, `darkRed`, `darkGreen`, `darkYellow`, `darkBlue`, `darkMagenta`, `darkCyan`, `darkWhite`.
  - These colors are always dark regardless of the current namespace.
- Brightness namespaces:
  - `bright` - bright colors. Example: `bright.red`.
  - `dark` - dark colors. Example: `dark.red`.
- `default` - the default color. Effectively, it resets the color to the terminal's default.
- Helpers for the 256 color mode:
  - `color(c)` - sets the color by an index.
  - `stdRgb256(r, g, b)`, `brightStdRgb256(r, g, b)`, `darkStdRgb256(r, g, b)` - sets the standard color by RGB values. RGB values are essentially boolean values.
  - `rgb256(r, g, b)` - sets the color by RGB values. Color components are in the range 0-255.
  - `hex256(hex)` - sets the color by a hex value (`0xRRGGBB`). Example: `hex256(0xFF0000)`.
  - `rgb6(r, g, b)` - sets the color by RGB values. Color components are in the range 0-5.
  - `grayscale256(gray)` - sets the color by the grayscale value. The intensity component is in the range 0-255.
  - `grayscale24(gray)` - sets the color by the grayscale value. The intensity component is in the range 0-23.
- Helpers for the true color mode:
  - `trueColor(r, g, b)` - sets the color by RGB values. Color components are in the range 0-255.
  - `trueGrayscale(gray)` - sets the color by the grayscale value. The intensity component is in the range 0-255.
  - `hexTrueColor(hex)` - sets the color by a hex value (`0xRRGGBB`). Example: `hexTrueColor(0xFF0000)`.
- Composite color helpers (auto-select true color or 256-color based on color depth):
  - `rgb(r, g, b)` - sets the color by RGB values. Color components are in the range 0-255.
  - `grayscale(gray)` - sets the color by the grayscale value. The intensity component is in the range 0-255.
  - `hex(hex)` - sets the color by a hex value (`0xRRGGBB`). Example: `hex(0xFF0000)`.
- Aliases:
  - `stdRgb(r, g, b)`, `brightStdRgb(r, g, b)`, `darkStdRgb(r, g, b)` - aliases for `stdRgb256()`, `brightStdRgb256()`, `darkStdRgb256()`.

This namespace is used by the `colorDecoration` namespace and, indirectly, by the `fg` and `bg` namespaces.

### Color namespace

The color namespace extends the extended color namespace above, adding/redefining:

- Standard colors:
  - `stdRgb(r, g, b)`, `brightStdRgb(r, g, b)`, `darkStdRgb(r, g, b)` - sets the standard color by RGB values. Unlike the extended color namespace, it doesn't use 256 colors but the standard color commands.

This namespace is used by the `fg` and `bg` namespaces.

### Bright namespace

Makes standard colors brighter. Opens a color or extended color (for `colorDecoration`) namespace.

Example: `bright.red`.

### Dark namespace

Makes standard colors darker. Opens a color or extended color (for `colorDecoration`) namespace.

Example: `dark.red`.

### Reset namespace

Defines resettable commands:

- Resettable SGR commands:
  - `font`, `bold`, `dim`, `italic`, `underline`, `blink`, `rapidBlink`, `inverse`, `hidden`, `strikeThrough`, `curlyUnderline`, `doubleUnderline`, `color`, `bgColor`, `overline`, `decorationColor`.
    Example: `reset.bold`.
- `all` - resets all the above. Example: `reset.all`.

### Style namespace

The interface provided directly by the `Style` class:

- `constructor(initState, currentState = initState, colorDepth = 24)` - creates a new style object.
  - The module provides a singleton exported as `style` and defined as `new Style({})`.
    Given that style objects are read-only, it usually makes sense to use it as a starting point
    for all styling rather than creating a new object.
- `add(string)` - adds SGR commands extracted from the string.
- `addState(state)` - adds the state.
- `mark(fn)` - marks the current state and calls a function with it.
- `getInitialState(fn)` - if an optional function is provided, it is called with the initial state and the current style object is returned to continue chaining. Otherwise, the initial state is returned.
- `getState(fn)` - if an optional function is provided, it is called with the current state and the current style object is returned to continue chaining. Otherwise, the current state is returned.
- `colorDepth` - returns the current color depth. It can be 1, 4, 8, or 24.
- `setColorDepth(depth)` - returns a new style object with the given color depth. It should be 1, 4, 8, or 24.
- `text(string)` - returns the given string with the SGR commands applied.
- `toString()` - returns the SGR commands as a string.
- Namespaces mentioned above: `fg`, `bg`, `bright`, `dark`, `reset`, `colorDecoration`.
- Color commands described in the color and the extended color namespaces.
  Used as-is, they change the foreground color.
- The color commands defined above prefixed with `bg` - used as-is, they change the background color.
  Examples: `bgRed`, `bgTrueColor(255, 0, 0)`.
- Color commands defined in the extended color namespace prefixed with `decoration` - used as-is, they change the decoration color (the underline color). Examples: `decorationRed`, `decorationHex(0xFF0000)`.
- Various aliases (see [style.js](https://github.com/uhop/console-toolkit/blob/main/src/style.js) for more details). The notable ones are:
  - `brightBlack` is aliased as `grey` and `gray`.
  - All `grayXXX` are aliased as `greyXXX`.
  - `colorDecoration` is aliased as `decoration`.
  - `fg` and `bg` are aliased as `foreground` and `background`.

## Function `s`

`s` is a tagged template literal for styling text:

```js
console.log(s`Hello, {{bold}}world{{reset.bold}}!`);
```

Static strings use a mustache-like syntax (`{{...}}`) for style commands.
Only argument-less accessors are supported; methods require interpolation (see below).

Two pseudo-commands are available: `save` pushes the current state onto a stack,
and `restore` pops it. Use them to temporarily change the state:

```js
console.log(s`{{green}}Hello, {{save.resetAll.brightYellow.bgRed}}cruel{{restore}} world!`);
```

Commands can be chained but must not end on a namespace. For example, `{{bright}}Hello{{red}}` is invalid.

If an interpolated argument is a function, it receives the current style and should return a style:

```js
console.log(s`Hello, ${style => style.hex(0xff0000)}world!`);

const error = style.reset.all.bright.yellow.bg.red;
console.log(s`Hello, {{save}}${style => style.addState(error.getState())}world{{restore}}!`);
```

All other arguments will be converted to strings and inserted. They can contain SGR sequences.

Because `Style` defines `toString()`, its objects can be used to set state too:

```js
const forceful = style.bold.black;
console.log(s`Hello, ${forceful}world!`);
```

By default, `s` starts with an empty state `{}`. Override it with the configuration form:

```js
const text = s({initState: null, setState: style.red})`Danger, Will Robinson! Danger!`;

// or

const warning = s({initState: null, setState: style.red});
console.log(warning`Danger, Will Robinson! Danger!`);
```

Internally it creates a new style object and sets its states: `new Style(initState, setState)`.

The style persists after the string ends:

```js
console.log(s`Hello, {{red}}world!`, 'this will be red too');
```

To prevent this, end with an explicit reset:

```js
console.log(s`Hello, {{red}}world!{{reset.all}}`, 'not red anymore');
```

Or use `c` to auto-reset.

## Function `c`

`c` is identical to `s` but automatically resets the style at the end:

```js
import {c} from 'console-toolkit/style.js';

console.log(c`Hello, {{red}}world!`, 'not red anymore');
```

## Exports

Exports:

| Name          | Description                                                          |
| ------------- | -------------------------------------------------------------------- |
| `RESET_STATE` | Re-export from [ansi/sgr-state.js](./Package:-ansi#ansisgr-statejs). |
| `Style`       | The main class.                                                      |
| `style`       | The singleton instance of the `Style` class.                         |
| `s`           | The `s` function.                                                    |
| `c`           | The `c` function.                                                    |

`style` is defined as:

```js
export const style = new Style({});
```

The default export is `style`.
