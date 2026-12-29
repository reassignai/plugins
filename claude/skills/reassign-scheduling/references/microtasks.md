# Microtasks (steps inside a block)

An ordered `checklist` keeps steps in one dial block. Any `kind` accepts steps
with normal access, even on `readOnly` events. A series shares a template.
Each occurrence has its own set of ticks.

## Read and replace steps

Read `find_event` or `get_schedule` first. `checklist` gives `{items:[{id, text, done}]}`.
Count items yourself. No `done`/`total` count exists. Absence means no steps.

Use `write_events` directly. You do not need the app's AI breakdown (`/microtasks`).
A `create` accepts a starter `checklist:{items}`.
For edits, use `{op:"checklist", id, items:[{id?, text, done?}]}`.
Send up to 100 steps of at most 200 characters each.

- `items` replaces the entire list for additions, removals, renames, and order changes.
  Never work from memory. Omitted steps disappear.
  Keep ids to preserve ticks except on a bare series id. Omit `id` for new steps.
  `items:[]` clears all steps.
- The op takes no `scope`. A bare series id edits all occurrences.
  With that id, the server drops `done` and clears base ticks. A recurring `create` also drops `done`.
  A one-off uses `done` to set the state.
  Copy `seriesId@YYYY-MM-DD` to edit one day's steps. Tell the user which target you used.

## Tick steps

Only tick steps the user reports as complete.
Use `{op:"checklist", id, check:["<item id>"]}` or `uncheck`.
Take ids from the previous result or a fresh read. Text cannot match.
An unknown id gives `not_found`. Reread. Tick one occurrence only.
Use `seriesId@YYYY-MM-DD` for repeats. The server refuses bare series ids for ticks.

A block needs steps before a tick. Send `items` first, then `check`/`uncheck`
in a separate call. Never combine both forms. Two ops on one event id
give "already modified by an earlier op". Separate `reflect` and `update` from `checklist` too.

Dial steps leave the name, time, and kind intact. They never sync to calendars or task apps.
Parked steps omit `done`. See inbox.md for the Microsoft To Do exception.
Ticks remain independent of focus intervals and `reflect`.
Never infer `kept` from steps or ticks from `kept`.

## Planning with microtasks

- Break down vague, dreaded, or large blocks when work stalls or the user requests steps.
  Leave other blocks intact.
  A 30-minute errand needs no list. Start with a step that can begin
  in under five minutes (adhd-methods.md §Chunking).
- Fit the list to the block. Allow about one step per focus interval.
  Twelve steps exceed a 45-minute block.
- If the user asks for steps, write a short concrete list.
  Otherwise propose it in chat first. After approval, write without another request.
  Show the `undoToken`.
- At review, offer to `capture` unticked steps of partial work into the Inbox.
