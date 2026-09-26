The toolkit was born out of frustration with the state of CLI interfaces.
Every time I wrote a new CLI utility I faced an uphill battle to create a compelling user experience.

The toolkit makes it easy to paint things in the terminal and provides common functionality in a cohesive way:

- Support for [ANSI escape sequences](https://en.wikipedia.org/wiki/ANSI_escape_code), mainly [CSI](https://en.wikipedia.org/wiki/ANSI_escape_code#CSIsection) and [SGR](https://en.wikipedia.org/wiki/ANSI_escape_code#SGR).
  - Colors, font styles, etc.
  - Bold, dim, italic, underline, etc.
  - Handling the cursor and the screen.
- Data-driven charts and tables with themes.
- Bitmap-based plotting and turtle graphics.
- Output facilities for creating updatable displays.
- And more.

# Foundations

The toolkit is built around three main concepts:

- Unicode.
- ANSI escape sequences (CSI and SGR).
- Text containers based on rectangular boxes.

The toolkit works with the following text containers:

- `strings` &mdash; an array of strings. Implemented in [strings.js](https://github.com/uhop/console-toolkit/blob/main/src/strings.js).
- `Box` &mdash; a rectangular box with a `box` property. Essentially `strings` where all lines are padded to equal width. Implemented in [box.js](https://github.com/uhop/console-toolkit/blob/main/src/box.js).
- `Panel` &mdash; a 2D array where each element contains a character and an SGR state. Implemented in [panel.js](https://github.com/uhop/console-toolkit/blob/main/src/panel.js).

Converting between the three containers is straightforward.

All toolkit facilities produce text containers. Objects implement `toStrings()`,
`toBox()`, and `toPanel()` methods, or a combination of them.

## Frozen presets

The objects the toolkit shares with every caller are frozen, so one caller can't change them for
the others. That covers spinner definitions, progress-bar skins, line, block, and chart themes, the
SGR tables in `ansi/sgr.js`, alphanumeric tables, symbol arrays such as `hBlocks8th`, and
`RESET_STATE`. Style objects are frozen too. To customize a preset, copy it:

```js
import {blocks} from 'console-toolkit/progress-bar/skins.js';

const mySkin = {...blocks, track: '·'};
```

Writing to a frozen object throws a `TypeError`.

# Strings

An array of strings. Individual strings cannot contain newlines or tabs but may include Unicode symbols and SGR sequences.

They are easy to work with:

```js
const strings = ['one', 'two', 'three'];

for (const line of strings) console.log(line);
```

`strings` are usually handled as immutable objects.

The module also provides clipping to a given length.

## `getLength(string)`

`getLength(string)` calculates the display width of a string, accounting for multi-code-point Unicode characters and excluding unprintable ANSI escape sequences.

# Box

Conceptually, `Box` is `strings` on steroids. All lines have the same display width (see `getLength()` above).

When converting from `strings` to `Box`, shorter lines are padded with a character and alignment of your choice.

`Box` provides efficient methods to manipulate it:

- Various padding methods.
- Stacking two boxes horizontally or vertically.
- Removing rows.
- Reversing vertically.

Boxes are immutable.

# Panel

`Panel` is a 2D array where each element contains a character and an SGR state.

It provides many methods to manipulate it:

- Extraction of a rectangular region as a panel.
- Copying a rectangular region from one panel to another.
- Copying a text container to a panel at a given position.
- Applying a function to a rectangular region of the panel.
- Filling a rectangular region with a character and/or SGR state.
- Combining individual states with an external state within a rectangular region.
- Various padding methods.
- Removing and inserting rows and columns.
- Resizing.
- Stacking with another panel horizontally or vertically.
- Transformations: transpose, rotate 90°, rotate 180°, rotate 270°, flip horizontally, flip vertically.

Panels are mutable — methods modify in place.

When converting from `strings` or `Box` to `Panel`, SGR sequences are parsed and assigned
to cells as state objects. When converting back, SGR sequences are recreated from states.

# ANSI escape sequences

The toolkit supports ANSI escape sequences: CSI and SGR.

SGR is a subset of CSI that governs how text appears on screen:

- Colors: standard 16 colors, 256 colors, and true colors.
- Bold, dim, italic, underline, strike-through, blinking, inverse text.

The remaining CSI sequences control the cursor and screen.

# Unicode

The toolkit relies on precise text positioning. JavaScript's `.length` property counts UTF-16 code units, not display columns — some characters span multiple code units. Strings must be interpreted to calculate their actual display width.

Unicode is used not only for natural language text but also for symbols and emojis that enrich the user experience.

The `getLength()` function handles this correctly.

## Double-wide symbols

Some Unicode characters are double-wide, occupying two columns in a monospaced font.
The exact rendering depends on the font, so correct display cannot be guaranteed with 100% certainty.

Emoji widths are built in. A grapheme is two cells wide when it's in Unicode's RGI emoji set
(`\p{RGI_Emoji}`), such as 👍, 👍🏽, 🇺🇸, or ❤️ with its emoji selector, or when it's an unqualified keycap
or a ZWJ sequence of two or more pictographs. A symbol with text presentation, such as ☃ or ❤
without the emoji selector (VS16), is one cell wide, as terminals draw it.

Combining marks and invisible formatting characters take no cells: nonspacing and enclosing marks,
zero-width space (U+200B), word joiner (U+2060), the byte order mark (U+FEFF), direction marks,
variation selectors, tags, and the rest of Unicode's `Default_Ignorable_Code_Point` and `Format`
characters. A mark joins the character before it, even at the start of a string. A spacing mark, such
as the vowel sign in Devanagari कि (two cells), adds its own width, as glibc's `wcwidth()` and tmux
draw it. The exceptions follow glibc's `wcwidth()`:
the soft hyphen (U+00AD), the prepended number marks such as U+0600, and the Hangul choseong filler
(U+115F) keep their width.

For East Asian characters, the toolkit can use the
[get-east-asian-width](https://www.npmjs.com/package/get-east-asian-width) package. If it's
installed, the toolkit uses it automatically; without it, East Asian characters are assumed to be
single-wide.

**_Warning:_** width detection is not 100% reliable. `get-east-asian-width` isn't listed as a
dependency in `package.json`, so install it explicitly.

**_Note on Bun_**: The package above is used on Bun too, so widths match Node and Deno. Only when it
isn't installed does `getLength()` fall back to [Bun.stringWidth()](https://bun.sh/docs/api/utils#bun-stringwidth-6-756x-faster-string-width-alternative), for the East Asian width of each character; the other rules stay the same. Its tables lag behind the package on some recently added wide characters, which it counts as one cell. Version 1.4.0 and earlier always used `Bun.stringWidth()` on Bun, and detected emoji with the
`emoji-regex` package, which counted text-presentation symbols such as ☃ as two cells.

# Unification of arguments

When a function expects a text container, it passes the argument through a conversion function. The same applies to SGR states:

| Object    | Function      | Source                                               |
| --------- | ------------- | ---------------------------------------------------- |
| `strings` | `toStrings()` | [strings.js](./Package:-strings#stringsjs)           |
| `Box`     | `toBox()`     | [box.js](./Module:-box#function-tobox)               |
| `Panel`   | `toPanel()`   | [panel.js](./Module:-panel#function-topanel)         |
| SGR state | `toState()`   | [ansi/sgr-state.js](./Package:-ansi#ansisgr-statejs) |

Any object can be converted to these types by implementing the corresponding method:

| Required object | Method        |
| --------------- | ------------- |
| `strings`       | `toStrings()` |
| `Box`           | `toBox()`     |
| `Panel`         | `toPanel()`   |
| SGR state       | `toState()`   |

You don't need to implement all methods — even one is enough. Implement only the efficient ones and rely on generic conversion for the rest.
