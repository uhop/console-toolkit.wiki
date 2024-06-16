The [strings.js](https://github.com/uhop/console-painter/blob/master/src/strings.js) module
provides helpers for working with strings. See [Concepts](./Concepts#strings) for more details.

`strings` is the simplest text container of the toolkit: an array of strings.

```js
const strings = ['one', 'two', 'three'];

for (const line of strings) console.log(line);
```

# `strings.js`

```js
import {getLength, toStrings} from 'console-painter/strings.js';
```

The module exposes the following names:

| Name | Return | Description |
|------|--------|-------------|
| `matchCsiNoGroups` | `RegExp` | Matches CSI sequences with no groups. |
| `matchCsiNoSgrNoGroups` | `RegExp` | Matches CSI sequences excluding SGR commands and no groups. |
| `getLength(string, matcher = matchCsiNoGroups)` | number | Returns the length of the string. |
| `getMaxLength(strings, matcher = matchCsiNoGroups)` | number | Returns the maximum length of the strings. |
| `clip(string, width, includeLastCommand = false, matcher = matchCsiNoGroups)` | string | Returns the clipped string. |
| `clipStrings(strings, width, includeLastCommand = false, matcher = matchCsiNoGroups)` | strings | Returns the clipped strings. |
| `toStrings(arg)` | strings | Creates a string array from variety sources. |

`getLength()` calculate the visible length of a string excluding invisible SGR commands and taking into
account Unicode code points that take up two UTF16 items. If it returns 5, it means that the string
will take exactly 5 characters on the screen.

`getMaxLength()` returns the maximum length of the strings by applying `getLength()` to each of them.

`clip()` clips the string to the given length and returns it. Just like `getLength()`, it takes into
account invisible SGR commands and Unicode code points that take up two UTF16 items. The `includeLastCommand` flag is used to include the last (invisible) command in the clipping after
the last character:

```js
const s = style.bold.text('X') + 'Y'; // '\x1B[1mX\x1B[mY'
const a = clip(s, 1);                 // '\x1B[1mX'
const b = clip(s, 1, true);           // '\x1B[1mX\x1B[m'
```

`clipStrings()` clips strings by applying `clip()` to each of them.

`toStrings(arg)` sanitizes its argument converting it to a string array:

* A function &mdash; calls it with no arguments and reapplies `toString()` to its result.
  * A function could return a function, but `toStrings()` restricts the recursion to 10 invocations.
* A number or a boolean &mdash; returns `[String(arg)]`.
* A string is split by newlines and returned as an array of strings.
* An array is copied (shallow) and returned as is.
* An object with a function property `toStrings()` is called and its result is returned.
* Other non-`null` objects are converted to strings (`String(arg)`) and `toString()` is reapplied to the result.
* For other objects an empty array is returned.

`strings` are capable to express almost all possible text rectangles:

* ['', ''] &mdash; 2 by 0 rectangle
* ['z'] &mdash; 1 by 1 rectangle
* [] &mdash; 0 by 0 rectangle

`strings` cannot express 0 by N rectangles.

## Exports

All objects described above are exported. There is no default export.
