The `output` package provides helpers to output text to the console.

# `output/show.js`

The [output/show.js](https://github.com/uhop/console-painter/blob/main/src/output/show.js) module
provides simple helpers to output text to the console.

## Function `log()`

The `log()` function is a simple wrapper around `console.log()`.

`log(text, options)` outputs `text` to the console:

* `text` &mdash; the text to output it can be any valid value that can be converted to a `Box`.
* `options` &mdash; an object with the following properties:
  * `endOfLineCommand` &mdash; a string, which is appended at the end of the line but before the new line.
    Defaults to `\x1B[m` (`RESET_ALL`).
  * `colorDepth` &mdash; the number of colors to use. Defaults to 24.

If `colorDepth` is less than 4 (16 colors), all CSI sequences will be removed from the output.

## Function `out()`

`out(text, options)` outputs `text` to the console. It is very similar to `log()`, but can output
to any `Writable` stream. For that purpose, `options` has an additional property:

* `stream` &mdash; the `Writable` stream to output to. Defaults to `process.stdout`.

## Class `Out`

`Out` is a class that can be used to output text to any `Writable` stream. Essentially, it is a repackaged
version of `out()` described above.

The class has the following members:

| Name | Return type | Description |
|------|-------------|-------------|
| `constructor(stream)` | `Out` | Creates a new `Out` object with the specified `stream`. |
| `stream` | `Writable` | The `Writable` stream to output to. |
| `colorDepth` | `number` | The number of colors to use. |
| `out(text, options)` | `this` | Outputs `text` to the stream. |

For [TTY](https://nodejs.org/api/tty.html#writestreamistty) streams `colorDepth` is initialized
using [stream.getColorDepth()](https://nodejs.org/api/tty.html#writestreamgetcolordepthenv).
For other streams it is assumed to be 1.

`out()` is the same as the stand-alone `out()` function above with the same parameters. The difference is
that `options.stream` is overridden with `this.stream`, and if `options.colorDepth` is not specified,
`this.colorDepth` is used.

## Function `debug()`

The `debug(string)` function is used to debug escape sequences. It prints non-printable characters in
the hexadecimal format using `console.log()`.

## Exports

All functions and classes are exported by name. There is no default export.
