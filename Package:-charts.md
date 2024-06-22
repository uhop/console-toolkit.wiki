The `charts` package provides bar/column charts for displaying data. The charts can be classified
into several types:

* Orientation:
  * Bar charts: horizontal rectangles.
  * Column charts: vertical rectangles.
* Comparative drawing:
  * Stacked: all values are stacked on top of each other.
  * Grouped: all values are grouped together in a cluster.
* Drawing elements:
  * Plain: each series is drawn with characters.
  * Frac: each series is draw as a rectangle with fractional width or height.
    * Uses `drawRealWidthBlock()` or `drawRealHeightBlock()` function of
      [Module: draw-block-frac](./Module:-draw-block-frac).
  * Block: each series is drawn as a rectangle.
    * Uses `drawBlock()` function of [Module: draw-block](./Module:-draw-block).
  * Block-frac: each series is drawn as a rectangle with fractional width or height
    to provide visual gaps between series.

Charts are drawn using numeric data and a theme.

Logically data is a 2D array of non-negative numbers. Data is represented as an array of series.
Series is an array of non-negative numbers or objects with the following properties:

* `value` &mdash; a non-negative number. All other values will be replaced with `0`.

The rest of properties are optional:

* `label` &mdash; a string that labels the value.
* `colorState` &mdash; a state object. See [Package: ansi](./Package:-ansi#state) for details.
* `state` &mdash; a state object.
* `symbol` &mdash; a character that will be used to draw the rectangle.

Not all charts can use all properties. See the documentation of the chart type for details.
For example, column charts don't use `label` property, while block-based charts don't use
`symbol` property.

`colorState` and `state` are combined together to form the final state object in this order.

All bar charts can be found in [bars/](https://github.com/uhop/console-painter/blob/main/src/charts/bars/).
All column charts can be found in [columns/](https://github.com/uhop/console-painter/blob/main/src/charts/columns/).

All charts are represented by drawing functions, which return strings and look like this: `drawBarChart(values, width, options)`.

The arguments `values` and `width` are required. The `options` argument is optional. `values` is the data
array described above. `width` is the width (or height for column charts) of the chart in characters.

The `options` argument is an object with the following properties:

* `theme` &mdash; a chart theme object. It is described below.
* `maxValue` &mdash; an optional maximum value. If not specified, the maximum value is calculated
  from the data. If it is value is `-1`, the data series will fit into `width`.
* `gap` &mdash; an optional gap between series in characters. If not specified, the gap is 0.
* `groupGap` &mdash; an optional gap between groups in characters. If not specified, the gap is 1.
  This property is used only for grouped charts.
* `initState` &mdash; an optional initial state object.
* `reverse` &mdash; an optional flag that reverses the order of the series. This flag is used
  to draw charts in an alternative order: from right to left or top to bottom.
* `rectSize` &mdash; an optional height of a bar (width of a column) in characters. Defaults to 1.
* `blockTheme` &mdash; an optional block theme object. See [block themes](./Package:-themes#block-themes) for details. This property is used only for block-based charts.
  * Additionally: `t`, `l`, `r` and `b` flags are used to draw (if set) the top, left, right and bottom borders.
* `drawEmptyBorder` &mdash; an optional flag that draws an empty border. This property is used
  only for block-frac-based charts. See [Module: draw-block-frac](./Module:-draw-block-frac) for details.

Example:

```js
import drawChart from 'console-painter/charts/bars/plain.js';

console.log('Stacked bars:');

const chart = drawChart(
  [
    [2, 1, 2],
    [5, 1, 4],
    [1, 1],
    [3, 1, 3]
  ],
  50
);

for (const line of chart) console.log(line);
```

All chart modules export `drawChart()` function by name and as the default export.

# `charts/bars/plain.js`

The [charts/bars/plain.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/plain.js)
module draws a chart with stacked bars.

# `charts/bars/plain-grouped.js`

The [charts/bars/plain-grouped.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/plain-grouped.js)
module draws a chart with grouped bars. See `charts/bars/plain.js` for details.

# `charts/bars/frac-grouped.js`

The [charts/bars/frac-grouped.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/frac-grouped.js)
module draws a chart with grouped fractional bars. The width of each bar is accurate up to 1/8th of
a character.

This chart ignores the `symbol` and `label` properties because it uses special symbols to represent bars.

# `charts/bars/block.js`

The [charts/bars/block.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/block.js)
module draws a chart with block-based bars.

Such bars consists of two major parts: a frame and a body. The body is filled with solid full blocks.
The frame is drawn with fractional blocks. In order to avoid visual gaps between bars, the frame is
not drawn on certain sides. It can be forced with the `t`, `l`, `r` and `b` flags. If a flag is falsy,
the corresponding part is not drawn.

This chart ignores the `symbol` and `label` properties because it uses special symbols to represent bars.
These symbols can be specified in the `blockTheme` option. See [Module: draw-block](./Module:-draw-block).

# `charts/bars/block-grouped.js`

The [charts/bars/block-grouped.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/block-grouped.js)
module draws a chart with grouped block-based bars. See `charts/bars/block.js` for details.

# `charts/bars/block-frac.js`

The [charts/bars/block-frac.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/block-frac.js)
module draws a chart with block-based fractional bars. This chart can use a fractional height for bars
specified by the `rectSize` option. See `charts/bars/block.js` for details.

# `charts/bars/block-frac-grouped.js`

The [charts/bars/block-frac-grouped.js](https://github.com/uhop/console-painter/blob/main/src/charts/bars/block-frac-grouped.js)
module draws a chart with grouped block-based fractional bars. See `charts/bars/block-frac.js` for details.

# `charts/columns/plain.js`

# `charts/columns/plain-grouped.js`

# `charts/columns/frac-grouped.js`

# `charts/columns/block.js`

# `charts/columns/block-grouped.js`

# `charts/columns/block-frac.js`

# `charts/columns/block-frac-grouped.js`

# `charts/themes/default.js`
