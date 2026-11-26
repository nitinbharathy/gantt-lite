# Tests

Browser tests, no Node. They run in headless Edge.

- Run: `sh test/run.sh`. The first line of the output is `PASS n/n` or `FAIL k/n` (k failures). Exit code is non-zero on FAIL.
- By hand: open `test/run.html` in a browser started with `--allow-file-access-from-files` (it fetches `gantt.html`).
- Set `EDGE=/path/to/msedge-or-chrome` to use another browser.

## How it works

`harness.js` (also `loadParser`) loads `gantt.html`'s inline script into a fresh iframe with `roadmap-sample.js` as data and a fixed clock, then returns the exact string `render()` assigned to `#cw.innerHTML`. Cases are listed in `CASES`. Add checks in `run.html` with `test(name, fn)` and `eq(actual, expected)`.

## What is covered

- **Page goldens**: `gantt.html` run in an iframe (`legacyRun`), for view, edit with an item selected, edit with a lane selected, lulls hidden, and today outside the chart. Compared to `golden/goldens.js`.
- **Renderer goldens**: the `gantt-render` block (`loadApi`) called directly with the same options on `roadmap-sample.js`, compared to the same goldens. Also checks that `renderGantt` does not mutate the model.
- **idPrefix**: two charts with different prefixes have no duplicate `id`s.
- **Escaping**: `<b>`, `&amp;`, quotes in title, lane name and info, months, quarter label and phase, lull label, item title and hover text. The SVG has no raw tags, parses as XML (the literal `<br>` in `data-d` is swapped out first, XML forbids `<` in attributes), shows the original text, and the tooltip expression gives the same text. Legend, lull checkbox label and Type options in `gantt.html` are only checked by looking for `esc(` in the source.
- **Structure**: one `g[data-l][data-i]` per item, one lane name per lane, lulls shown or hidden, diamonds on milestones, dashes on TBC items.
- **Edge cases**: no lanes, empty lane (also in edit mode), zero-width item, item ending at the last week, milestone bar under half a week (diamond only), label right / left / inside in white, unknown type.
- **normalize**: warnings for unknown type, reversed or out-of-range weeks, months not matching quarters, non-contiguous quarters; none for `roadmap-sample.js` and `roadmap.js`; `lanes` and `kinds` shared with the input; defaults for a minimal input.
- **Save round trip**: `ser()` output from the page, evaluated back, equals `roadmap-sample.js` as JSON.
- **Parser** (`loadParser`, the `gantt-parse` block's `parseRoadmap(text)`, a data-only reader that never executes the text): `roadmap.js` and `roadmap-sample.js` give the same known-name data as `evalData`, no warnings; `header` is the text before `const editable=`; `ser()` output parses back to the sample data; hostile input (`fetch(...)`, IIFE, trailing statement, `[].constructor`, template literal, `let`/`var`, `new`, spread, operators, `import`, `__proto__`/`constructor`/`prototype` keys) gives an error and `window.__pwned` stays unset; accepts single quotes, trailing commas, comments, negative/decimal/exponent numbers, escapes, unquoted keys, missing final `;`; errors carry a line number, unknown const warns, missing `lanes`, empty input, 60-level nesting, duplicate const and over 2 MB are errors; never throws on garbage (6 tests, 37 in total).

**Editor smoke test** (`sh test/smoke.sh`, same output contract): loads the real `gantt.html` in an iframe with `roadmap-sample.js` as data and drives the editor with synthetic DOM events (view toggles, hover tip, select, drag move/resize/reorder, undo/redo, panel fields, delete keys, lanes, types, inline rename, Export into a stubbed clipboard). Any `window.onerror` or `console.error` in the page fails the test. Save and Discard are never clicked. Not covered: real mouse or keyboard input, the real file pickers, Discard, and the today line.

**File handling** (tests 14 to 22 in `smoke.html`): Open, Save, New and Autosave run against fake in-memory file handles (`fakeFile`: `getFile`, `createWritable`, `queryPermission`, `requestPermission`, a settable `lastModified`), with `showOpenFilePicker` and `showSaveFilePicker` stubbed on the iframe window. They check: Open applies another plan (heading, lanes, legend, lull label, drag with the new week count) and is not dirty; a file with a code line gives an error and keeps the old chart; Save writes header + `ser()` to the opened handle with no second picker call, header kept byte for byte, re-parsed output equals the live data; Save with no handle uses the open picker once; New gives one `Lane 1`, the first Save calls the save picker once with the default header and the second does not; Autosave writes once after the debounce (`window.AUTOSAVE_MS` shortens it), does nothing without a handle, and refuses to write when `lastModified` changed outside (message shown, manual Save overwrites after confirm); undo and redo after Open. Waits poll the status text, so a slow machine does not make them flaky.

**Check by hand** (not testable here): the handle surviving a page reload (IndexedDB is not reliable in the headless iframe), the "Reopen" button and the browser permission prompt, the real file pickers, and the Autosave setting surviving a reload. See the checklist in `REFACTOR.md`.

## Goldens

`golden/goldens.js` holds the expected SVG per case. Recapture only when the output is meant to change: `sh test/capture.sh`, then review the diff.

They are `.js` files (`window.GOLDEN=...`) because a file:// page can load data by script tag but not read other files freely.
