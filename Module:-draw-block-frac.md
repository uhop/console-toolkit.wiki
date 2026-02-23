The [draw-block-frac.js](https://github.com/uhop/console-toolkit/blob/main/src/draw-block-frac.js) module
draws blocks with fractional width or height using 1/8th-step Unicode block characters.

# Function `drawRealWidthBlock()`

`drawRealWidthBlock(realWidth, height, drawEmptyBorder = false)` draws a block with the specified
dimensions. `height` is an integer value. `realWidth` is a float value, which will be interpreted
using 1/8th steps (0.125).

`drawEmptyBorder` controls whether a trailing space is added when the fractional part is close to 0 but nonzero:

```js
import {drawRealWidthBlock} from 'console-toolkit/draw-block-frac.js';

const box1 = drawRealWidthBlock(3.5, 1);
box1.width === 4;

const box2 = drawRealWidthBlock(3.1, 1);
box2.width === 4;

const box3 = drawRealWidthBlock(3.01, 1);
box3.width === 3;

const box4 = drawRealWidthBlock(3.01, 1, true);
box4.width === 4;

const box5 = drawRealWidthBlock(3, 1, true);
box5.width === 3;
```

Returns a `Box`. The integer part is filled with full blocks; the fractional part is on the right.

# Function `drawRealHeightBlock()`

`drawRealHeightBlock(width, realHeight, drawEmptyBorder = false)` draws a block with the specified
dimensions. `width` is an integer value. `realHeight` is a float value, which will be interpreted
using 1/8th steps (0.125).

Similar to `drawRealWidthBlock()`, but oriented vertically with the fractional part on top.

# Exports

The `drawRealWidthBlock()` and `drawRealHeightBlock()` functions are exported by name.
