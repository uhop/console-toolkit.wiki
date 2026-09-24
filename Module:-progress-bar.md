The [progress-bar.js](https://github.com/uhop/console-toolkit/blob/main/src/progress-bar.js) module
draws a one-line progress bar with 1/8th-cell precision.

# Function `drawProgressBar()`

`drawProgressBar(fraction, width, options)` returns a string exactly `width` cells wide. `fraction`
is the completed part, clamped to the range 0&ndash;1; a non-finite value draws an empty bar. With
the default fill, the cell at the boundary uses a 1/8th-step Unicode block, so the bar moves
smoothly:

```js
import {drawProgressBar} from 'console-toolkit/progress-bar.js';

drawProgressBar(0, 10); // '░░░░░░░░░░'
drawProgressBar(0.55, 10); // '█████▌░░░░'
drawProgressBar(1, 10); // '██████████'
```

`options` is an object with the following optional properties:

- `fill` &mdash; the character for the filled part. Default: `fullBlock` (█). With any other
  character, only whole cells are filled.
- `track` &mdash; the character for the unfilled part. Default: `shadeLight` (░).
- `fillStyle` &mdash; a style for the filled part: any object with a `text()` method, such as a
  `Style` from [style](./Module:-style). Default: no styling.
- `trackStyle` &mdash; a style for the unfilled part. Default: no styling.

```js
import style from 'console-toolkit/style.js';
import {drawProgressBar} from 'console-toolkit/progress-bar.js';

const bar = drawProgressBar(0.42, 30, {fillStyle: style.bright.cyan, trackStyle: style.dim});
console.log(`${bar} 42%`);
```

To redraw a bar in place while work progresses, return it from an
[Updater](./Package:-output) frame.
