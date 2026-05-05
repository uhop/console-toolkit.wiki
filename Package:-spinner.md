The `spinner` package provides updatable text components, including spinners.

# `spinner/index.js`

The main entry point: [spinner/index.js](https://github.com/uhop/console-toolkit/blob/main/src/spinner/index.js).

Exports:

- `Spinner` class of `spinner/spinner.js` module exported by name.
- `spin()` function of `spinner/spin.js` module exported by name and as the default export.

```js
import spin, {Spinner} from 'console-toolkit/spinner/index.js';
```

# `spinner/spinner.js`

[spinner/spinner.js](https://github.com/uhop/console-toolkit/blob/main/src/spinner/spinner.js)
provides `SpinnerBase` (foundation for updatable texts) and `Spinner` (instantiated with a spinner definition).

## Class `SpinnerBase`

Members:

| Name                     | Return type   | Description                                                                                                   |
| ------------------------ | ------------- | ------------------------------------------------------------------------------------------------------------- |
| `constructor(isStarted)` | `SpinnerBase` | Creates a new `SpinnerBase` instance.                                                                         |
| `isStarted`              | boolean       | Returns `true` if the spinner is started.                                                                     |
| `isActive`               | boolean       | Returns `true` if the spinner is active.                                                                      |
| `isFinished`             | boolean       | Returns `true` if the spinner is finished.                                                                    |
| `state`                  | string        | Gets/sets the state of the spinner.                                                                           |
| `reset()`                | &mdash;       | Resets the spinner.                                                                                           |
| `nextFrameIndex(length)` | number        | Gets the next frame index from `0` to `length - 1`.                                                           |
| `tick()`                 | `this`        | Advances internal state by one step (state-aware). Read-only after — call `getFrame()` to read the new frame. |
| `getFrame()`             | string        | Returns the frame string at the current index. Read-only — does not mutate.                                   |
| `nextFrame()`            | string        | Convenience: calls `tick()` then `getFrame()`. Equivalent to the pre-1.3 `getFrame()` advance-and-return.     |

`state` can be one of the following string values:

- the empty string (`''`) &mdash; the spinner is not started.
- `'active'` &mdash; the spinner is active.
- `'paused'` &mdash; the spinner is paused.
- `'finished'` &mdash; the spinner is finished.

`reset()` resets the spinner to its initial state.

`nextFrameIndex(length)` cycles through frame indices.

`tick()` advances frame state per spinner state (no-op while paused). `getFrame()` reads the current frame without mutating. `nextFrame()` is the convenience combo for the common render-tick use case.

> **Migration from `< 1.3.0`:** `getFrame()` used to advance and return in one call. It now only reads. Replace direct render-loop calls of `getFrame()` with `nextFrame()` to preserve the old advance-on-call animation. `Updater` was updated internally and prefers `nextFrame()` automatically when targets implement it.

`SpinnerBase` provides `getFrame()` as a stub returning a static string — override in subclasses.

`SpinnerBase` implements the same interface as an updater object in [output/updater.js](./Package:-output#class-updater).

## Class `Spinner`

Members:

| Name                                        | Return type | Description                       |
| ------------------------------------------- | ----------- | --------------------------------- |
| `constructor(spinnerDefinition, isStarted)` | `Spinner`   | Creates a new `Spinner` instance. |

`Spinner` extends `SpinnerBase` and overrides `tick()` (state-aware advance across `frames` / `notStarted` / `finished` arrays) and `getFrame()` (reads the current frame from the array matching the current state).

`spinnerDefinition` is an object with the following properties:

- `frames` &mdash; an array of frames. Each frame is a strings value or anything coercible to strings. See [Concepts: strings](./Concepts#strings).
- `notStarted` &mdash; an array of frames used when the spinner is not started. Defaults to `[' ']`.
- `finished` &mdash; an array of frames used when the spinner is finished. Defaults to `['✓']`.

This class is used to create spinners defined in `spinner/spinners.js` (see below).

## Exports

`SpinnerBase` is exported by name. `Spinner` is exported by name and as the default export.

# `spinner/spin.js`

[spinner/spin.js](https://github.com/uhop/console-toolkit/blob/main/src/spinner/spin.js)
provides `spin()` — a tagged template literal that creates an updatable string.
Returns a `SpinnerBase`-based object.

```js
import spin, {Spinner} from 'console-toolkit/spinner/index.js';
import {bouncingBall} from 'console-toolkit/spinner/spinners.js';
import {Updater} from 'console-toolkit/output/updater.js';

const spinner = spin`Spinner: [${new Spinner()}], ${new Spinner(bouncingBall)}, state: ${state => state}`;
const updater = new Updater(spinner);

if (updater.writer.isTTY) {
  updater.update(); // draw the initial frame now
  updater.startRefreshing();
} else {
  updater.final(); // just draw the last frame
}

// Example - Spinner: [⠸], (    ● ), state: active
```

The following arguments are supported:

- a function &mdash; it will be called `fn(state)` and should return a string.
- a `SpinnerBase` object &mdash; its parent's state is propagated and `tick()` advances per render frame; `getFrame()` is called to read the current string.
- an array of strings &mdash; its elements will be used sequentially.
- a string &mdash; it will be used as is.

## Exports

`spin()` is exported as the default export.

# `spinner/spinners.js`

[spinner/spinners.js](https://github.com/uhop/console-toolkit/blob/main/src/spinner/spinners.js)
exports a collection of spinner definitions. See the file for details.
