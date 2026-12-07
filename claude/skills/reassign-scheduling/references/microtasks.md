# Microtasks (steps inside a block)

An event can carry an ordered **microtask checklist** — the steps that make the
block up ("Outline", "Draft the intro", "Send it"). The block stays *one* block
on the dial. Microtasks work on **any** `kind` with the same access as the
other tools. A **template** (the steps, shared across a series) is separate
from a per-occurrence **done set** (the ticks of one day).

- **Read.** A block that carries steps serializes a `checklist` block:
  `{items: [{id, text, done}]}`. There is no `done`/`total` count; count the
  items yourself. It's omitted on a block with no
  steps — read absence as "none", not an error. Keep the item `id`s from the
  read; they're how you edit or tick one step without disturbing the others.
- **Set the steps** with `write_events`' `checklist` op and `items`:
  `{op:"checklist", id, items:[{id?, text, done?}]}` — up to 100 steps, text
  ≤200 chars. A `create` op can also carry a starter `checklist: {items}`.
  It **replaces the whole list**, so add, rename, remove, and reorder are all
  expressed as the resulting list: read the current items first, then send the
  full list you want kept. Keep an existing item's `id` to preserve its checked
  state (not on a bare series id; see Addressing); omit `id` to add a new step. `items: []` clears the checklist.
- **Tick steps off** with the same op and `check` / `uncheck`:
  `{op:"checklist", id, check:["<item id>"]}`. Each entry must be an item `id`
  from a read; text does not match. An unknown id fails the op with
  `not_found` — re-read rather than guessing. Ticking a block that has no steps
  yet is refused, so the `items` edit must land **first, in an earlier call**.
- **One op per event, per call.** Two ops targeting the same event id in one
  batch are refused outright ("already modified by an earlier op"). So a
  `checklist` op carries *either* `items` *or* `check`/`uncheck` — never both —
  and setting steps then ticking one means **two sequential `write_events`
  calls**, not two ops in one. The same rule blocks pairing a `checklist` op with
  a `reflect` or `update` op on that event: send them one call at a time.
- **Addressing.** The `checklist` op takes no `scope`. A bare series id edits
  the template of the whole series; a `seriesId@YYYY-MM-DD` id edits one day's
  steps only. Ticking off is **always** per-occurrence: on a recurring series,
  use the `seriesId@YYYY-MM-DD` id from the read, so Monday's ticks can never
  land on Tuesday. A checkoff on a bare series id is refused. On a bare series
  id, the server does not store `done` in `items`, and the edit clears ticks
  that the series base held; a recurring `create` also drops `done` from its
  starter list. On a one-off event, `done` in `items` sets the state.
- **Local metadata, never synced.** Steps do not touch the block's name, time,
  or kind. The steps of a dial event never go to **any** provider: not a
  calendar and not a task app. (A Microsoft To Do Inbox item is different; see
  inbox.md.) A calendar-linked block carries steps safely. A `readOnly` event
  also accepts a `checklist` op.
- **Independent of reflect and focus intervals.** Done steps do not mark the
  block `kept`, and a `kept` mark ticks no step. Do not infer one from the
  other. Parked blocks carry steps with no `done` (inbox.md).
- **Write steps directly** with the checklist op. The in-app AI breakdown
  (`/microtasks`) is not necessary.

## Planning with microtasks

- **Break down what stalls, not everything.** Add steps when a block is vague,
  dreaded, or big ("Taxes"); make the first step one that starts in under five
  minutes (adhd-methods.md §Chunking). A 30-minute errand needs no checklist.
- **Size the steps to the block.** Use about one step per focus interval, and
  few enough to fit the block: a 45-minute block with twelve steps will fail.
- **Respect authorization.** If asked to add steps, write a small, concrete
  list; otherwise propose it first. Do not ask again after the user has agreed.
- **Leftover steps are the next intention.** Offer to `capture` the unticked
  steps of a partly done block into the Inbox.
