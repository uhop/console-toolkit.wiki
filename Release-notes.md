# Release notes

## 1.4.0 — 2026-06-19

**Charts: zero-value data points keep their slot.** `charts/columns/block-frac` and its `frac-grouped` variant dropped `0` values instead of drawing a zero-height column, collapsing the chart so its width equalled the count of non-zero values — the remaining columns shifted left and merged. A `0` now occupies its column slot as an empty/zero-height column, matching `columns/plain` and `columns/block` and restoring the documented `0`-vs-`null` distinction (`null` = no data, `0` = a real zero). `bars/*` were unaffected. New visual tests: `tests/manual/test-chart-columns-zero-bins.js` and `tests/manual/test-chart-bars-zero-bins.js`.

**`ChartTheme` no longer requires `value`.** `ChartTheme` was typed `ChartDatum[]`, but `ChartDatum.value` is required — so a value-less theme entry carrying only styling (`colorState`/`symbol`/`state`) was a type error and `checkJs` consumers had to cast `theme` to `any`. A theme never supplies `value` (it always comes from the data), so `ChartTheme` is now `Partial<ChartDatum>[]`.

**Subpath exports trimmed to folder names.** The file-shape subpath exports `./box`, `./panel`, `./strings`, `./style` were removed from `package.json#exports`. Import those modules via the `./*` wildcard with the `.js` extension instead — `import Box from 'console-toolkit/box.js'`. The folder entries (`./ansi`, `./plot`, `./spinner`, `./table`, `./turtle`) are unchanged. This aligns the export map with the runtime-portability convention (no per-file transforming entries). Docs, type tests, and the wiki were updated to the `.js` form.

**`s`/`c` template configurators chain.** `makeBq` was refactored to the `bqSpawn` polymorphic-tag shape with a `verifyStrings` sniff and a recursive configurator, so `s({initState})({setState})` now recurses through configurator calls instead of dead-ending after the first reconfiguration.

**Tooling & conventions.** Every `src/*.js` now carries a `// @ts-self-types="./<file>.d.ts"` directive so IDE hover defers to the `.d.ts` sidecars. `LICENSE` switched to the verbatim SPDX BSD-3-Clause text (GitHub now detects the license correctly). `package.json` gained `llms`/`llmsFull` fields. AGENTS.md adopted the no-narrating-comments rule (synced to the `*rules` mirrors). Dev deps refreshed.

## 1.3.0 — 2026-05-04

**Spinner API split.** `SpinnerBase.getFrame()` previously advanced the frame index and returned the new frame in one call — making it impossible to peek at the current frame or render the same frame twice. Split into three: `tick()` advances state, `getFrame()` reads the current frame without mutating, and `nextFrame()` is the convenience combo (`tick()` + `getFrame()`) for the common render-tick path. **Migration:** if you were calling `spinner.getFrame()` in a render loop, replace with `spinner.nextFrame()` to preserve the old animation behavior. `Updater` was updated internally and prefers `nextFrame()` automatically when the target implements it; existing function-based updaters are unaffected.

**Latent `RESET_STATE` mutation fix.** `src/ansi/sgr-state.js` aliased `state = RESET_STATE` on encountering the `'0'` (RESET_ALL) command, then subsequent commands wrote to `state.bold`, `state.fg`, etc. — mutating the exported `RESET_STATE` constant in place. After `commandsToState(['0', '1'])`, `RESET_STATE.bold === '1'`. Latent because no current call path triggered it within a polluting+reading sequence, but downstream consumers composing SGR states across requests would have seen surprises. Fixed by spreading `{...RESET_STATE}` at the alias site and adding a defensive copy in `toState(null)`.

**Bug fixes.** `src/charts/utils.js` `allocateSizes` divided by `maxValue=0` when callers passed an all-zero series, propagating `NaN` through `Math.floor`. `src/charts/{columns,bars}/frac-grouped.js` had the same div-by-zero in direct division paths. `src/charts/bars/{block-frac,frac-grouped,block}.js` crashed on empty inner series via `blocks[0].box.length`. `src/box.js` `Box.makeBlank` and the entire pad family (`padLeftRight`, `padTopBottom`, `padRight`/`Left`/`Top`/`Bottom`) didn't guard `n <= 0`; `String.repeat(-1)` throws RangeError. `Spinner.getFrame()` returned `undefined` when the active state-array had a different length from the previous frame's array. `src/charts/bars/plain.js` `defaultDrawItem` returned `''` for null cells, underfilling row width.

**`toStrings()` extended.** Now coerces `bigint` and `symbol` to `[String(arg)]`; previously they returned `[]`. `null` and `undefined` still return `[]` (semantic "nothing"). Borderline behavior change — additive in practice since callers passing these primitives expected stringification, not silent dropping.

**Named `EMPTY_CELL_SENTINEL`.** The `'\x07'` BELL character used by `panel.put()` to mark empty cells is now exported as `EMPTY_CELL_SENTINEL` from `console-toolkit/panel.js`. The literal still works; the export is for readability.

**API documentation cleanup.** `Panel.applyFn`, `Panel.fill`, and `Panel.clear` `.d.ts` overloads now declare the `options?: SplitOptions` parameter that's actually accepted at runtime (forwarded to grapheme width detection). `Box.pad` and `Panel.pad` `.d.ts` cross-reference each other to explain why `Panel.pad` has no `symbol` parameter (Panel pads null cells; Box pads char runs). `Spinner.getFrame` migration documented in `wiki/Package:-spinner.md`.

**Convention shift: no JSDoc in `.js` files.** All JSDoc blocks were stripped from `src/*.js` files (75 files, 2003 lines deleted). The `.d.ts` sidecar is now the sole API contract — JSDoc duplicated the surface and rotted out of sync. Side benefit: the strip dissolved a TS 6.0 internal compiler error in `src/plot/index.js` that was triggered by `@returns {this}` JSDoc on prototype-augmentation. Added rule to `AGENTS.md` and synced to the `*rules` mirror files.

**Performance.** `src/plot/draw-rect.js` op-mode hoist — replaced ~10 `value > 0 ? a|m : value < 0 ? a^m : a&~m` ternary expansions in tight loops with a single `apply` closure decided once at function entry. `src/plot/bitmap.js:toBox()` switched from `row += word & mask ? one : zero` (in 3-deep loops) to a reused `chars` array + `.join('')` per row. `src/plot/to-quads.js` replaced `accumulator.map(i => quadrants[i]).join('')` with an inline `for ... row += quadrants[k]` at two sites. `src/turtle/draw-line-art.js` added per-call caches for theme-key lookups (`v_*`, `h_*`, `t_*_*`, `w_*`) keyed by raw theme strings — string concat on cache miss only. `src/charts/columns/draw-grouped.js` replaced `newData.push(...new Array(N).fill(null))` with a plain `for` loop. Earlier in the cycle: hoisted `Object.keys(RESET_STATE)` to a module-level `RESET_KEYS` in `sgr-state.js` and removed redundant `Array.from(s)` in `output/writer.js`.

**Refactors.** `src/panel.js` extracted `normalizeState` and `normalizeRegionArgs` module helpers, collapsing 5 + 4 duplicated coercion blocks (−45 lines). `src/themes/lines/*.js` (10 files) and `src/themes/utils.{js,d.ts}` collapsed to a data-driven `makeLineTheme(definitions)` helper — each theme file becomes pure data + 2 lines of glue (−69 lines across 10 files; public API preserved, both named `lineTheme` and `default` exports kept).

**Maintenance.** `.github/workflows/tests.yml` got explicit `permissions: contents: read` (closes the open CodeQL alert). `.github/dependabot.yml` rewritten with `versioning-strategy: 'increase-if-necessary'` (npm) and grouped `*-deps` patterns for both ecosystems — cuts the per-direct-dep PR firehose while preserving security-advisory PRs. Dev deps refreshed: `@types/node` 25.5→25.6, `prettier` 3.8.1→3.8.3, `tape-six` 1.7.13→1.9.0, `tape-six-proc` 1.2.8→1.2.9, `typescript` 6.0.2→6.0.3.

**Docs synced.** `wiki/Package:-spinner.md` documents the `tick`/`getFrame`/`nextFrame` split with a migration note. `wiki/Package:-output.md` documents that `Updater` prefers `nextFrame()` over `getFrame()` on its target. `wiki/Package:-strings.md` lists `bigint` and `symbol` in `toStrings` input handling. `wiki/Module:-panel.md` mentions the `EMPTY_CELL_SENTINEL` named constant alongside the literal. `llms.txt` and `llms-full.txt` regenerated — the Spinner section in `llms-full.txt` was wildly wrong before (listed a `spin(message, options)` API that never existed). `ARCHITECTURE.md` line 67 fixed (was claiming "Every `.js` file has JSDoc").

## Earlier releases

- 1.2.15 — TypeScript 6.0 compatibility, updated dev deps, CI, license year.
- 1.2.14 — Updated dev deps.
- 1.2.13 — Fixed spinner `.d.ts` export, added TS type tests, stricter type checking, updated dev deps.
- 1.2.12 — Minor bug fixes, improved test coverage, documentation corrections.
- 1.2.11 — Improved docs for brevity and clarity, added script descriptions, added AI workflows.
- 1.2.10 — Added TypeScript typings, JSDoc, minor bug fixes, updated dev deps.
- 1.2.9 — Updated dev deps.
- 1.2.8 — Updated dev deps.
- 1.2.7 — Updated dev deps.
- 1.2.6 — Updated dev deps.
- 1.2.5 — Updated dev deps.
- 1.2.4 — Updated deps.
- 1.2.3 — Updated deps + more tests.
- 1.2.2 — Updated deps.
- 1.2.1 — Added support for `Bun.stringWidth()`.
- 1.2.0 — Refactored `strings`.
- 1.1.1 — Minor bugfixes in `Table`, some improvements, updated deps.
- 1.1.0 — Minor improvements, enhanced `Writer` and `Updater`.
- 1.0.0 — Initial release.
