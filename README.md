# gantt-lite

A single-page roadmap timeline chart. Hand-written SVG and JS, no build step, no dependencies. Open the HTML in a browser.

## Files

- `gantt.html`: the chart, with an in-page editor.
- `roadmap.js`: the data and config. This is the file you edit.

Keep both in the same folder. The page loads `roadmap.js` with a `<script>` tag, because pages opened from `file://` can't `fetch()`.

## Use

1. Open `gantt.html` in a browser.
2. Edit `roadmap.js` and refresh.

## Data format

Time is in weeks from the start date, 4 weeks to a month. The full spec, with rules, a minimal example and notes for LLMs, is in [ROADMAP-FORMAT.md](ROADMAP-FORMAT.md). The comment header in `roadmap.js` is a short version. In short:

- `lanes`: each has a name, optional `info` phrases and a list of `items`. Each item gets its own row.
- item: `t` title, `k` type (sets colour), `s` `[startWeek, endWeek]`, `d` hover text, `ms` 1 for a milestone diamond, `tbc` 1 for a dashed pale bar.
- `kinds`: item type to legend label and colour.
- `months`, `quarters`, `lulls`: the axis, quarter headings and hatched calendar lulls.
- `startDate`: date of week 0 (`"YYYY-MM-DD"`). The red today line is drawn from the current date, with the date shown beside it.

## Edit mode

Set `const editable=true` in `roadmap.js`, then click **Edit** in the top right.

- Drag a bar sideways to move it in time. Drag an end to resize it.
- Drag a bar up or down to reorder it within its lane. A drag locks to the direction you start in, so release and drag again to move it the other way.
- Click a bar to select it. Click it again to rename it in place.
- The bottom panel edits type, lane (moves the item to the end of another lane), weeks, hover text, milestone and TBC. It also reorders (up/down buttons) and deletes items.
- Click a lane name (left column) to edit the lane in the bottom panel: name, description (free text, wrapped on the chart), move up/down, delete lane. **+ Add lane** at the bottom of the chart adds a new one. Deleting a lane deletes its items; Ctrl+Z restores it.
- **Types** (top right, in edit mode) opens the types editor: colour picker and label per item type, **+ Add type**, and Delete. Deleting a type that items use asks first and moves those items to the first remaining type. The legend and bars update live.
- **Ctrl+Z** undoes and **Ctrl+Shift+Z** (or **Ctrl+Y**) redoes, up to 200 steps. A drag, a typing burst or a button click is one step. History is lost on reload. Inside a text field Ctrl+Z stays the browser's own text undo.
- **Delete** or **Backspace** deletes the selected item (not while typing in a field).
- **Esc** or a click on an empty part of the chart unselects.
- **Save** writes to `roadmap.js` through a file picker (Chrome or Edge only).
- **Copy data** copies the new data to the clipboard. Paste it over everything from `const editable` down in `roadmap.js`.
- **Discard** reloads the page and drops unsaved changes.

Save rewrites everything from the `const editable` line down, so keep the comment header above it.

## Open, Save, New, Autosave

Chrome or Edge only (they need the File System Access API). Other browsers can still use **Copy data**.

- **Open** (view mode) picks a `roadmap.js` file, reads it without running it, and shows it. A file with code in it, or a syntax error, is refused with a message and the page is left as it was. If you have unsaved changes it asks first.
- **Save** writes back to the same file, so you pick it once. The comment header above `const editable` is kept as it is. With no file chosen yet, Save asks for one.
- The page remembers the last opened or saved file. On the next visit it shows that file instead of the `roadmap.js` next to the page. If the browser wants permission again, a **Reopen <name>** button appears; click it. If remembering is not possible (for example on some `file://` setups) the page simply shows `roadmap.js` as before.
- **New** (view mode) starts an empty plan: one lane, the current types, months and quarters kept. The first Save asks where to create the file and adds a short header comment pointing to `ROADMAP-FORMAT.md`. New and Open are hidden while you edit: leave edit mode first, which settles unsaved changes (Autosave writes them, otherwise it asks to Save or Discard).
- **Autosave** (checkbox in the ▾ menu next to Save, shown while editing; the History title says when it is on) saves 1.5 s after your last change to the file you opened or saved. It never asks for a file by itself. Your choice is remembered. Before each write it checks the file has not changed since the page last read or wrote it (for example someone or an LLM edited `roadmap.js`). If it has, nothing is written, Autosave turns off and the status reads "File changed on disk. Not saved. Reload (Discard) or Save to overwrite". **Save** then overwrites after a confirmation; **Discard** reloads.

## Version history

History is in the **▾ menu next to Save** in edit mode. No one has to name or take versions: they are kept automatically, in this browser, as a list of timestamps with a summary of what changed (for example "Saved · 2 items added, 1 changed").

- A version is taken on the first change after a file is opened, on every Save, on an Autosave (at most one every 10 minutes), and before Discard, Open, New and Restore. A version whose plan matches the newest one is skipped, ignoring comments, key order and the editable flag.
- **Preview** shows a version read-only, in its own window, and changes nothing. **Restore this version** is offered there. It brings the version back as unsaved changes. The state you had is kept as a "Before restore" version first, so Restore can be undone from History. **Download** saves a version as a `.js` file.
- **Pin** a version (the pin icon, or **⋯ > Save version in file**) to keep it in the file: a `const versions` block at the end, written right away. Pinning or naming the current version first saves your unsaved changes to the file too (the pin shows an amber dot when it will), so the pinned copy and the file agree. Pinning an earlier version writes only the block. It then goes wherever the file goes: another browser, another machine, or whoever you send it to. Naming a version (click its title, or **⋯ > Name**) pins it too. Each pinned version is a full copy of the plan, so the file grows with each one; History shows a note when a file keeps more than 10. Unpin (**⋯ > Remove version from file**) to take one out. Pin is off until a file is open, because there is nowhere to keep the version.
- Each row shows its name, or its date and time when it has none, with what caused it and what changed underneath. A row opens in preview only from its **Preview** button, not by clicking the row. Pinned versions are never removed. The rest are thinned: all from the last hour, then the newest per hour for a day, then the newest per day for 30 days.
- **View mode** has a version dropdown next to the heading when the file holds pinned versions. Pick one to see it read-only (a note and **Back to current** appear). It lists the file's own versions, so it also works on a shared copy with `editable=false`. Clicking Edit always starts from the current plan.
- History is kept per file, by its location. A copy of a file, or another file with the same name, has its own history. If you rename or move a file outside the app, the app sees a different file and starts a new history (its pinned versions come along, since they are in the file). Apart from pinned versions, history lives in the browser and does not travel with the file, so clearing site data erases it; use Download to keep a copy. Download saves just that version's plan, without the pinned versions.

## Notes

- A page opened from `file://` can't know its own folder, so the Save picker may not start there. The browser remembers the last folder after the first use.
- Set `editable=false` to hide editing for a read-only copy.
