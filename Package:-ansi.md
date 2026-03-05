The `ansi` package provides ANSI codes for terminal output, helpers, and
an SGR state machine (colors and text styles).

See the [Wikipedia article](https://en.wikipedia.org/wiki/ANSI_escape_code) for a full reference. The most important module for users is `ansi/sgr-state.js` described below.

# `ansi/index.js` AKA `ansi`

The main user-facing module: [ansi/index.js](https://github.com/uhop/console-toolkit/blob/main/src/ansi/index.js).
Re-exports `ansi/csi.js` and `ansi/sgr.js`, plus a few additional constants:

| Name             | Description                                         |
| ---------------- | --------------------------------------------------- |
| `CURSOR_SAVE`    | Save the current cursor position.                   |
| `CURSOR_RESTORE` | Restore the previously saved cursor position.       |
| `CURSOR_GO_UP1`  | Move the cursor up one line.                        |
| `CURSOR_DELETE`  | Delete the character under the cursor.              |
| `ESC`            | The escape character. Used to form other sequences. |

# `ansi/csi.js`

[ansi/csi.js](https://github.com/uhop/console-toolkit/blob/main/src/ansi/csi.js)
provides CSI sequences (including SGR from `ansi/sgr.js`).
See [CSI](https://en.wikipedia.org/wiki/ANSI_escape_code#CSIsection) for details.

Cursor-related:

| Name                 | Description                                            |
| -------------------- | ------------------------------------------------------ |
| `CURSOR_UP1`         | Move the cursor up one line.                           |
| `CURSOR_DOWN1`       | Move the cursor down one line.                         |
| `CURSOR_FORWARD1`    | Move the cursor forward one character.                 |
| `CURSOR_RIGHT1`      | Alias of `CURSOR_FORWARD1`.                            |
| `CURSOR_BACK1`       | Move the cursor backward one character.                |
| `CURSOR_LEFT1`       | Alias of `CURSOR_BACK1`.                               |
| `CURSOR_NEXT_LINE1`  | Move the cursor to the beginning of the next line.     |
| `CURSOR_PREV_LINE1`  | Move the cursor to the beginning of the previous line. |
| `CURSOR_COLUMN1`     | Move the cursor to the specified column.               |
| `CURSOR_HOME`        | Move the cursor to the beginning of the screen.        |
| `CURSOR_SAVE_POS`    | Save the current cursor position.                      |
| `CURSOR_RESTORE_POS` | Restore the previously saved cursor position.          |
| `CURSOR_NORMAL`      | Show the cursor.                                       |
| `CURSOR_INVISIBLE`   | Hide the cursor.                                       |

Some codes look similar to those in `ansi/index.js` but use different escape sequences.

Clearing:

| Name               | Description                                           |
| ------------------ | ----------------------------------------------------- |
| `CLEAR_SCREEN`     | Clear the screen.                                     |
| `CLEAR_SCREEN_ALL` | Clear the screen and scrollback buffer.               |
| `CLEAR_EOS`        | Clear from the cursor to the end of the screen.       |
| `CLEAR_BOS`        | Clear from the beginning of the screen to the cursor. |
| `CLEAR_LINE`       | Clear from the current line.                          |
| `CLEAR_EOL`        | Clear from the cursor to the end of the line.         |
| `CLEAR_BOL`        | Clear from the beginning of the line to the cursor.   |

Screen:

| Name             | Description                            |
| ---------------- | -------------------------------------- |
| `SCREEN_SAVE`    | Save the current screen.               |
| `SCREEN_RESTORE` | Restore the previously saved screen.   |
| `SCREEN_ALT_ON`  | Enable the alternative screen buffer.  |
| `SCREEN_ALT_OFF` | Disable the alternative screen buffer. |

Again, some codes overlap with `ansi/index.js` but use different sequences.

# `ansi/sgr.js`

[ansi/sgr.js](https://github.com/uhop/console-toolkit/blob/main/src/ansi/sgr.js)
provides SGR sequences with all supporting constants and functions.
See [SGR](https://en.wikipedia.org/wiki/ANSI_escape_code#SGR) for details.

Key constants:

```js
// Standard colors
const Colors = {
  BLACK: 0,
  RED: 1,
  GREEN: 2,
  YELLOW: 3,
  BLUE: 4,
  MAGENTA: 5,
  CYAN: 6,
  WHITE: 7,
  DEFAULT: 9
};

// Supported SGR commands
const Commands = {
  RESET_ALL: '0',
  BOLD: '1',
  DIM: '2',
  ITALIC: '3',
  UNDERLINE: '4',
  BLINK: '5',
  RAPID_BLINK: '6',
  INVERSE: '7',
  HIDDEN: '8',
  STRIKETHROUGH: '9',
  DEFAULT_FONT: '10',
  RESET_FONT: '10',
  FONT_GOTHIC: '20',
  RESET_BOLD: '22',
  RESET_DIM: '22',
  RESET_ITALIC: '23',
  RESET_UNDERLINE: '24',
  RESET_BLINK: '25',
  RESET_RAPID_BLINK: '25',
  RESET_INVERSE: '27',
  RESET_HIDDEN: '28',
  RESET_STRIKETHROUGH: '29',
  CURLY_UNDERLINE: '4:3',
  RESET_CURLY_UNDERLINE: '24',
  DOUBLE_UNDERLINE: '21',
  RESET_DOUBLE_UNDERLINE: '24',
  EXTENDED_COLOR: '38',
  BG_EXTENDED_COLOR: '48',
  DEFAULT_COLOR: '39',
  BG_DEFAULT_COLOR: '49',
  RESET_COLOR: '39',
  RESET_BG_COLOR: '49',
  OVERLINE: '53',
  RESET_OVERLINE: '55',
  DECORATION_COLOR: '58',
  DECORATION_DEFAULT_COLOR: '59',
  RESET_DECORATION_COLOR: '59'
};
```

Key helper functions:

| Function                | Return                | Description                                                          |
| ----------------------- | --------------------- | -------------------------------------------------------------------- |
| `reset(command)`        | string or `undefined` | Returns the reset command for the given command.                     |
| `setCommands(commands)` | string                | Returns a well-formed SGR sequence from the given array of commands. |
| `colorNumber(color)`    | number                | Returns the number of the given color.                               |

`reset()` takes a code (string or number) or a command name from `Commands` and returns the corresponding reset command, or `undefined` if not found.

`setCommands()` takes an array of commands or a string and returns a well-formed SGR sequence. An empty string or array produces `RESET_ALL`.

`colorNumber()` takes a color name or number and returns a sanitized color number suitable for forming color commands.

# `ansi/sgr-state.js`

[ansi/sgr-state.js](https://github.com/uhop/console-toolkit/blob/main/src/ansi/sgr-state.js)
is the most important user-facing module — it defines the SGR state machine.

## State

The state is defined as the following structure:

```js
const RESET_STATE = {
  bold: null,
  dim: null,
  italic: null,
  underline: null,
  blink: null,
  inverse: null,
  hidden: null,
  strikethrough: null,
  overline: null,
  foreground: null,
  background: null,
  decoration: null,
  font: null
};
```

Property names correspond to command names in `Commands` above.

Each property can be:

- `null` — reset (corresponds to a `RESET_XXX` command, e.g., `RESET_BOLD`).
- `undefined` — unknown / not set.
- a string — set to the given command value (e.g., `Commands.BOLD`).
  - Some properties accept multiple commands: `underline` can be `UNDERLINE`, `DOUBLE_UNDERLINE`, or `CURLY_UNDERLINE`.
  - Color properties (`foreground`, `background`, `decoration`) can be a command string
    for standard colors, or an array of commands for extended colors (3 elements for 256-color, 5 for true color).

> Note: `bold` and `dim` share the same reset command but are treated as independent states
> by most terminals. The toolkit keeps them separate; however, resetting one resets both.

`RESET_STATE` has all properties set to `null` (fully reset). An empty `{}` means "unknown state".
`{bold: '1'}` means bold is on, other properties unchanged.

Functions:

| Function                                       | Return | Description                                                                                                                          |
| ---------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `toState(state)`                               | state  | Sanitizes a state.                                                                                                                   |
| `extractState(string, initState)`              | state  | Extracts a state from the given string and adds it to the initial state.                                                             |
| `combineStates(...states)`                     | state  | Combines multiple states into one in the given order.                                                                                |
| `commandsToState(commands)`                    | state  | Takes an array of commands and returns a state.                                                                                      |
| `addCommandsToState(state, commands)`          | state  | Takes an array of commands and adds them to the state.                                                                               |
| `stateToCommands(state)`                       | array  | Takes a state and returns an array of commands.                                                                                      |
| `stateTransition(prevState, nextState)`        | array  | Takes two states and returns an array of commands corresponding to the transition from the previous state to the next state.         |
| `stateReverseTransition(prevState, nextState)` | array  | Takes two states and returns an array of commands corresponding to the reverse transition from the next state to the previous state. |
| `stringifyCommands(commands)`                  | string | Takes an array of commands and returns a string representation of them as an SGR sequence.                                           |
| `optimize(string, initState = {})`             | string | Takes an SGR sequence and an initial state and returns an optimized version of it.                                                   |

`toState()` sanitizes its input: `null` → `RESET_STATE`; objects with `getState()` are called;
strings are passed through `extractState()`; everything else returns `{}`.

`extractState()` parses SGR sequences from a string and merges them into the initial state. Non-SGR text is ignored.

`stateTransition()` produces the minimal commands to go from one state to another.
`stateReverseTransition()` produces the reverse — used for cleanup sequences.
It is not an exact inverse because it must handle `undefined` properties.

`optimize()` replaces all SGR sequences in a string with minimal equivalents, preserving other text.

# `ansi/sgr-constants.js`

[ansi/sgr-constants.js](https://github.com/uhop/console-toolkit/blob/main/src/ansi/sgr-constants.js)
exports commonly used SGR commands as pre-built escape sequence strings.

Provided commands:

- Common SGR commands:
  - `BOLD`, `DIM`, `ITALIC`, `UNDERLINE`, `BLINK`, `RAPID_BLINK`, `INVERSE`, `HIDDEN`,
    `STRIKETHROUGH`, `OVERLINE`.
- Reset commands:
  - Reset all: `RESET_ALL`, `RESET` (an alias of `RESET_ALL`).
  - Individual resets (prefixed with `RESET_`):
    `RESET_BOLD`, `RESET_DIM`, `RESET_ITALIC`, `RESET_UNDERLINE`, `RESET_BLINK`,
    `RESET_RAPID_BLINK`, `RESET_INVERSE`, `RESET_HIDDEN`, `RESET_STRIKETHROUGH`,
    `RESET_OVERLINE`.
  - Reset colors and fonts: `RESET_COLOR`, `RESET_BG_COLOR`, `RESET_FONT`.
- Color commands:
  - Foreground color names: `BLACK`, `RED`, `GREEN`, `YELLOW`, `BLUE`, `MAGENTA`, `CYAN`, `WHITE`.
  - Bright foreground color names prefixed with `BRIGHT_`: `BRIGHT_BLACK`, `BRIGHT_RED`, `BRIGHT_GREEN`,
    `BRIGHT_YELLOW`, `BRIGHT_BLUE`, `BRIGHT_MAGENTA`, `BRIGHT_CYAN`, `BRIGHT_WHITE`.
  - Background color names prefixed with `BG_`: `BG_BLACK`, `BG_RED`, `BG_GREEN`, `BG_YELLOW`,
    `BG_BLUE`, `BG_MAGENTA`, `BG_CYAN`, `BG_WHITE`.
  - Bright background color names prefixed with `BG_BRIGHT_`: `BG_BRIGHT_BLACK`, `BG_BRIGHT_RED`,
    `BG_BRIGHT_GREEN`, `BG_BRIGHT_YELLOW`, `BG_BRIGHT_BLUE`, `BG_BRIGHT_MAGENTA`, `BG_BRIGHT_CYAN`,
    `BG_BRIGHT_WHITE`.
  - Explicit foreground color names prefixed with `FG_`: `FG_BLACK`, `FG_RED`, `FG_GREEN`,
    `FG_YELLOW`, `FG_BLUE`, `FG_MAGENTA`, `FG_CYAN`, `FG_WHITE`.
  - Explicit bright foreground color names prefixed with `FG_BRIGHT_`: `FG_BRIGHT_BLACK`,
    `FG_BRIGHT_RED`, `FG_BRIGHT_GREEN`, `FG_BRIGHT_YELLOW`, `FG_BRIGHT_BLUE`, `FG_BRIGHT_MAGENTA`,
    `FG_BRIGHT_CYAN`, `FG_BRIGHT_WHITE`.
  - Gray aliases: `GRAY` and `GREY` as aliases of `BRIGHT_BLACK`, `BG_GRAY` and `BG_GREY` as
    aliases of `BG_BRIGHT_BLACK`, `FG_GRAY` and `FG_GREY` as aliases of `FG_BRIGHT_BLACK`.

## Exports

There is no default export.
