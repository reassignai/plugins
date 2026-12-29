# Inbox (parked blocks)

The Inbox holds untimed intentions. A `plannedDate` or a window through
`plannedUntil` (inclusive) groups an item by day. Otherwise it stays in Someday.
Normal MCP trial or subscription rules apply.

## Read the Inbox

`get_schedule` gives the full `inboxCount`. `includeInbox:true` returns `inbox`
items from the top, 50 per page. An empty tray omits `inboxCount` without the flag.
With it, expect `inboxCount:0`, `inbox:[]`, and `nextInboxOffset:null`.

Each item gives `{id, name, kind, areaId, activityTypeId, projectId, projectSectionId, priority}`
(taxonomy.md §Links on events and Inbox items).
Items in sections add `projectSectionName` (taxonomy.md §Project sections).
Optional fields include `notes`, `sourceUrl`, `durationMinutes`, `plannedDate`,
`plannedUntil`, and `checklist`. No `overdue` flag exists.
Compare the last planned day with `now`.
`find_event {query}` searches names without project or priority filters (context.md).

Combine these filters with `includeInbox:true`. Without it, expect `validation`.

- `inboxPlannedOn` keeps days or windows that cover the ISO date.
  Today and future dates exclude overdue work. Read without filters for overdue items.
- `inboxProjectId` selects a project id or `"none"` for no project.
  An unknown id matches nothing without error.
- `inboxMinPriority` (0–4) sets the minimum inclusive `priority`.

Only filtered reads give `inboxMatchedCount`. Even `inboxMinPriority:0` counts.
Pass `nextInboxOffset` as `inboxOffset` with unchanged filters until you cover the requested scope.
Only `null` marks the end. Restart pagination after writes because order can change.

## Write with `manage_inbox`

Send up to 50 `ops`. The batch defaults to atomic. Use `partial:true` to retain successes.
A returned `undoToken` reverses the whole call through `undo_changes`.

### Capture and update

- Use `capture` with `name` for a task the user named. Keep the chosen name.
  Supply known details for later placement. Optional fields include `notes`,
  `durationMinutes` (5–1440), `kind` (default `blocking`), `areaId`, `activityTypeId`,
  `projectId`, `projectSectionId`, `priority`, and `checklist`.
  You can add `plannedDate` with optional `plannedUntil`. For `calendarId`, see §Inbox Source.
  For `sourceUrl` and `enrich`, see §Captured from a page.
- Use one `capture_text` op for raw `text` (1–2000 characters) from a pasted list,
  dictation transcript, or page selection. AI splits it into 1–10 named blocks.
  Text can supply notes, duration, day (today through one year ahead in the user's zone), and checklist.
  Send `notes`, `durationMinutes`, `kind`, `areaId`, `activityTypeId`, `projectId`,
  `priority`, `plannedDate`, `plannedUntil`, `sourceUrl`, or `calendarId` only by user choice.
  They override AI for every block. Omit `name`, `checklist`, and `projectSectionId`.
- `capture_text` returns `{created:[item…], source}` in text order.
  `source:"text"` indicates no AI split due to access, model failure, timeout,
  or more than 5 `capture_text` ops per batch.
  The first line supplies the name and other lines supply notes.
  This fallback succeeds. Never retry it. One undo removes all blocks.
- `update` uses `id` and keeps omitted fields. Clear `areaId`, `activityTypeId`,
  or a stale `sourceUrl` with `null`. `plannedDate:null` restores Someday and clears the end.
  `plannedUntil:null` restores a single day. Any window end must follow the planned day.
  Dates sync to linked tasks. A recurring task date change gives `read_only`.
  Direct the user to the task app (calendars.md).
- `projectSectionId` assigns a section on `capture` or `update`.
  Capture without `projectId` takes the section's project. A different project gives `validation`.
  An unknown section gives `not_found`. On update, `null` clears the section.
  A project change clears it unless the op supplies a section in the new project.
  Dial events lack sections. A `schedule` followed by `park` loses the section.

### Place and park

Both ops preserve `kind`, `projectId`, and `priority`.
Each reverses the other even after the undo window.

- `schedule` removes the item by `id` and places it at local datetime `start`.
  `durationMinutes` sets its length. Add `recurrence` to repeat.
  Event spans range from 5 minutes to 168 hours.
  A prior `park` in the same call frees its time.
  Blocking clashes give `conflict` and `nearestSlots`. A blocking event fully inside a group joins it.
  For partial overlap follow groups.md §Add, move and resize.
- `park` returns an unreviewed native or owned-calendar one-off by event `id` to the tray.
  Recurring, sleep, reviewed, and unowned events give `permission`. Relay the reason.
  A park removes the calendar copy but retains the calendar. A new `schedule` publishes there again.
  The item gets a new `id` and the event day as `plannedDate`.
  `deletedIds` holds the old event id.

### Microtasks

Use `checklist:{items:[{id?, text}]}` on `capture` or `update`
(up to 50 items, 200 characters each). Send the full replacement list and keep ids from the read.
`items:[]` clears it. Parked items have no occurrence to tick until `schedule` (microtasks.md).
Steps survive placement and return. `park` preserves ticks but item reads hide them.
A later one-off `schedule` restores them.
A Microsoft To Do Inbox checklist syncs both ways with the task.

### Delete a task

`delete` removes an item by `id` and completes a linked task.
For `manage_inbox` or `delete_events` `delete`, use `mode:"delete"` only if
the user asks to delete the task itself. This permanently deletes the task in its app.
Linear sends the issue to the trash. Supply a bare id without `scope`.
No task link or an old TickTick history copy gives `validation`. Omit `mode` in those cases.
Undo gives `conflict` after the app receives the deletion.

## Inbox Source

`capture` and `capture_text` accept an optional `calendarId` for each new item's Source.

- When the user names a task list, send its id. Otherwise omit the list id. Resolve a writable task list
  from `integrations` → `sources` → `calendars` to create a task there.
  Without sync access, expect `permission` and `feature:"calendar_sync"`.
  An unusable list gives `validation`.
- Omit `calendarId` for defaults. If `projectId` has a "Create tasks in" list,
  that list wins. If it cannot accept an item, the item stays in Reassign only.
  Without a project default, use `defaultCalendarId` from `integrations`.
  A task list default creates a task for every plain capture.
  A calendar default publishes on placement. Without a default, the item stays local.
- With no `calendarId` on `capture_text`, AI selects a list only if the text names it.
  It never picks one from the topic. `null` keeps items local even with defaults or a list in the text.

Tell the user when a project or account default list will also create a task.
`get_schedule` hides item Source and project defaults.
The server creates the task after the call returns. Failure leaves only the Reassign item.
Undo deletes the task in its app or sends the Linear issue to the trash.

## Captured from a page

Use these fields only for real page content. Exclude typed or dictated intentions.

- On `capture` or `update`, send the full page address with its scheme in `sourceUrl`
  (maximum 2048 characters). A bare domain gives `validation`.
  Reassign shows a clickable source chip and never parses the address.
  `get_schedule` returns it.
  Send only the address of the page that the text came from.
- For raw page text, use `enrich:true` on `capture`. This lets AI improve `name`,
  estimate `durationMinutes`, and extract explicit `checklist` items before save.
  `enriched` lists the fields. Supplied fields win except the name.
  Never use this for a name the user chose.
  Without AI access, during outages or timeouts, or above ten enriched captures per batch,
  the original capture succeeds unchanged. Never retry it.

## Planning with the Inbox

1. Capture tasks without clear times and work beyond capacity.
   Use a planned day or window when known. Never invent a start.
   Keep the steps of one intention in one `checklist`.
2. For day plans or free slots, read `includeInbox:true` and follow all relevant pages.
   Use `inboxPlannedOn` for a direct date question.
   Offer today's planned items and overdue items first. Then weigh actual deadlines,
   `priority`, importance, dependencies, capacity, area, type, and energy.
   Match hard work to peaks and admin to dips. Propose slots and `schedule` on approval.
3. If `plannedUntil` or the single `plannedDate` precedes today, check whether the item still matters.
   Offer placement today, `update` for another date, Someday (`plannedDate:null`), or `delete`.
4. Offer to `park` skipped or unfinished work before you mark the day. Do not drop it.
   A reflect status prevents this ("Reviewed activities can't be added.").
   Health can set it first.
   To carry the remainder forward after refusal, `capture` a new item.
   If the block has steps, send only the unticked ones as its `checklist`.
