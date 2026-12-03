# Backlog (parked blocks)

The **backlog** is the user's Inbox of *parked blocks*: intentions captured
without a time yet ("wash the car", "call the dentist"). An optional
`plannedDate`, or a window with inclusive `plannedUntil` ("sometime Fri–Sun"),
groups the untimed block under a day instead of Someday. Inbox uses the same
active-trial/subscription access as the rest of MCP.

- **Read** through `get_schedule`: `backlogCount` is the true tray total (absent
  for an empty tray). `includeBacklog:true` gives items, top first, 50 a page.
  Each item is `{id, name, kind, areaId, activityTypeId, projectId, priority}`
  (SKILL.md §Projects and priority), plus `notes`, `sourceUrl`, `durationMinutes`,
  `plannedDate`, `plannedUntil`, and `checklist` when set. There is no
  `overdue` flag: compare the end of the planned day/window with `now`
  yourself. Use `find_event {query}` for name search; it has no project or
  priority filter (references/context.md). `manage_inbox` is the write surface.
- **Filters.** These filters need `includeBacklog:true` (else `validation`).
  You can use them together:
  - `backlogPlannedOn` (ISO date) keeps the blocks whose planned day or window
    covers that day.
  - `backlogProjectId` keeps one project id, or `"none"` for no project. An
    unknown id matches nothing and gives no error.
  - `backlogMinPriority` (0–4) keeps `priority` >= the value.

  An **overdue block never matches a today/future filter** (its window has
  passed); use an unfiltered read when looking for overdue work.
- **Pagination.** Item reads return `nextBacklogOffset` (null when complete),
  and `backlogMatchedCount` only when a filter is set (a
  `backlogMinPriority: 0` filter also counts as set). Follow a non-null offset
  with `backlogOffset` and the same filters until the requested scope is
  covered; the first page is not the whole Inbox. After a tray write, restart
  pagination because its order may change.
- **Write** through `manage_inbox` (`ops`, ≤50, atomic by
  default — set `partial:true` for best-effort). Each op is one of:
  - `capture` — create a parked block (`name`, optional `notes`,
    `durationMinutes` (5–1440), `kind` (default `blocking`),
    `areaId`/`activityTypeId`, `projectId`, `priority`, an optional
    `plannedDate` or `plannedDate`+`plannedUntil` window, optional
    `checklist`, optional `calendarId` — see §Inbox Source below, and optional
    `sourceUrl`/`enrich` — see §Captured from a page below).
  - `capture_text` — give raw user input as `text` (1–2000 chars): a pasted
    list, a dictation transcript, a page selection. Reassign's AI splits it
    into 1–10 blocks, each with a name, and notes, a length, a day (today to a
    year out, in the user's zone) and a `checklist` when the text gives them.
    The optional `notes`, `durationMinutes`, `kind`, `areaId`/`activityTypeId`,
    `projectId`, `priority`, `plannedDate`/`plannedUntil`, `sourceUrl` and
    `calendarId` go to every block and win over the AI; send one only when the
    user chose it. There is no `name` or `checklist` field. The result is
    `{created: [item…], source}` in the text order. `source: "text"` means
    the AI did not run: no plan access, a model failure or timeout, or more
    than 5 `capture_text` ops in one batch. Then the first line is the name
    and the other lines are the notes. It never fails for that reason, so do
    not retry it. One undo removes every block. Use `capture` when the user
    names a task, because a name the user chose must stand.
  - `update` — edit one by `id`. An omitted field keeps its value; `null` on
    `areaId`/`activityTypeId` clears the link. `plannedDate: null` moves it back
    to Someday (clearing any window end); `plannedUntil: null` collapses the
    window to its single day; a set `plannedUntil` must fall after the planned
    day. On a **task-app-linked** block, `manage_inbox` writes the planned
    date or window back; a recurring task's date is provider-owned and refused
    with `read_only` (the user changes it in that app — references/calendars.md).
    `sourceUrl: null` clears a stale link off a block the user is keeping.
  - `remove` — delete one by `id`. On a task-linked block it completes the
    task in its app.
  - `schedule` — **place** a parked block (`id`) on the dial at `start` (a
    local datetime; its `durationMinutes` sizes it; set `recurrence` to repeat)
    and lift it off the tray. The new event takes the item's `kind`,
    `projectId`, and `priority`. It obeys the event rules: a span of 5 minutes
    to 168 hours, and an overlap with a blocking event fails with `conflict`
    plus `nearestSlots`. A blocking one-off block fully inside a group joins
    it as a task, with a row note. A blocking block that partly overlaps a
    group is refused (calendars.md §Groups and time shields). An earlier
    `park` in the same call frees its time.
  - `park` — **move** a dial event (`id`) back into the tray; the item keeps the
    event's `kind`, `projectId`, and `priority`. Works only on a native or
    owned-calendar one-off that has not been reviewed; a recurring, sleep,
    reviewed, or not-owned event is refused with `permission` (relay the
    reason). A park of a calendar-linked event removes its calendar copy but
    remembers the calendar, so a new schedule republishes there. The item
    gets a new `id` (`deletedIds` holds the event id) and keeps the event's
    day as `plannedDate`.
- **Microtasks on a parked block.** `capture` and `update` both take
  `checklist: {items:[{id?, text}]}` (≤50 items, ≤200 chars each). It
  **replaces the whole list**, so send every item you want kept (keep the ids
  from the read); `items: []` clears them. Template-only — a parked block has no
  occurrence, so there is nothing to tick off until `schedule` puts it on the
  dial (SKILL.md §Microtasks). The steps survive the park ↔ place round-trip, so a
  breakdown of a parked intention now is not wasted work. A `park` also keeps
  the ticked steps, but the item read does not show them. A later `schedule`
  as a one-off event gives them back. The checklist of a Microsoft To Do Inbox
  item syncs both ways with the task in To Do.
- **Delete a task.** `mode: "delete"` on a `manage_inbox` `remove`, or on a
  `delete_events` `delete`, also deletes the linked task in its app for good.
  A Linear issue goes to the Linear trash. Send it only when the user asks to
  delete the task itself, not only the block. The `delete` takes the bare id,
  with no `scope`. An item or event with no task link, or an old TickTick
  history copy, is `validation`: remove it without `mode`. The undo is a
  `conflict` after the delete reached the app.
- A recorded `undoToken` reverses the whole call with `undo_changes`.
  `schedule` and `park` are also **inverses** for use after the window.

### Inbox Source

`capture` and `capture_text` take an optional `calendarId`, the Source of each
new item.

| `calendarId` | Effect |
|---|---|
| a task list `id` | The item is also created as a task in that list. The id must be a writable task list from `integrations.sources[].calendars[]`. |
| omitted | When the item has a `projectId` and that project has a default task list ("New tasks go to"), the server puts the item in that list. If that list cannot take a new item, the item stays in Reassign only. Else the item takes `integrations.defaultCalendarId`. A task list default creates a task for **every** plain capture. A calendar default publishes the item when it is placed. No default: Reassign only. |
| `null` | Reassign only, also when a default is set or the text names a list. |

- On `capture_text` with no `calendarId`, the AI sends an item to a list only
  when the text names that list ("add to Todoist Work: call the bank"). It
  never picks a list from the topic.
- A list id without sync access is `permission` with `feature:"calendar_sync"`;
  a list that cannot take a new item is `validation`.
- The task is created after the call returns. A failed create leaves the item
  in Reassign only. The undo deletes the task in its app (a Linear issue goes
  to the Linear trash).
- `get_schedule` does not show the Source of an item or the default list of
  a project.
- Send a `calendarId` only when the user named the list. Tell the user when a
  project or account default list will also create the task.

### Captured from a page

A parked block can record **where it came from**. Both fields are for material
grabbed off a real page — not for an intention the user typed or dictated.

- **`sourceUrl`** — the http(s) address the block was captured from, on
  `capture` and `update`. It's provenance, not a note: the user sees a source
  chip they can click, and Reassign never parses it. `get_schedule` echoes it
  back. Only ever point it at the page the text actually came from — anything
  else is a link the user clicks expecting one thing and gets another.
- **`enrich: true`** on a `capture` — Reassign's own AI cleans the capture up
  before it's saved: a better `name`, an estimated `durationMinutes`, and any
  `checklist` items the captured text spells out. The result lists the filled
  fields in `enriched`. **Raw captures only.** It may *rename*
  the block, and a name the user chose has to stand, so never set it on
  something they said. Fields you send win; only the name can be replaced.
  It never fails a capture — no AI entitlement, a model outage, a
  timeout, or more than ten enriched captures in one batch all just land the
  block exactly as you sent it, so don't retry a capture that came back plain.

### Planning with backlog

Treat the tray as a first-class part of the plan, not a side list:

- **Capture instead of cram.** When a task has no clear time, the day is full,
  or the user lists more than fits, `capture` it; a park is the externalize
  step, not a failure. For a day but no time ("sometime Friday"), capture with
  a `plannedDate` (or window); do not invent a start time.
- **Plan-the-day pulls from the tray — planned-for-today first.** For free
  slots or "plan my day", read `includeBacklog:true` and follow pagination.
  Offer blocks planned for today and overdue ones first, then by `priority`,
  importance, dependencies, and fit, with area/type + energy (demanding work →
  a peak; admin → the dip). Propose, then use a `manage_inbox` `schedule` op.
  Keep `backlogPlannedOn` for the direct question ("what did I plan for
  Friday?").
- **Surface overdue intentions.** A block whose `plannedUntil` (or
  `plannedDate`, without a window) is before today slipped past its window.
  Check that it still matters, then offer to place it today, re-plan it
  (`update`), send it to Someday (`plannedDate: null`), or `remove` it.
- **Review sweeps leftovers back.** Offer to `park` a skipped or unfinished
  block; do not drop it. `park` refuses an event that has a reflect status, so
  park it *before* you mark the day, or `capture` a fresh block after. A health
  source can write that status first; then use `capture`.
