# Groups and time shields

A **group** (`isGroup:true`) reserves a timed blocking span for related work.
Tasks supply the busy time. Tools call a task "an activity in a group".
A time shield (`accepts`) limits areas and activity types. `show_day` adds `(group)`.
See calendars.md §Event kinds (the third axis) for load.

## Tasks

Reassign determines membership from times. It stores no separate task.
A timed event fully inside the group becomes a task and keeps its kind.

- Exclude `reference`, Health records, all-day events, and groups.
  Synced, imported, or invited (`readOnly`) events can qualify.
- In two groups, `groupId` names the shorter one.
  Both include the task in `taskIds` and `overMinutes`.
- Change start times to reorder tasks. `freeSlots` treats the group as busy.
  To add work, put it fully inside the span.
- Groups never clash with their tasks. Overlapping blocking tasks clash.
  A blocking event across a group edge clashes with the group.

## Read fields

| Field | Where | Meaning |
|---|---|---|
| `isGroup` | each event read, `find_event` hits | `true` on a group. |
| `accepts` | each event read, `find_event` hits | `{areaIds, activityTypeIds}`, each list `string[]` or null, or null (no shield). A null list accepts any. |
| `taskIds` | `get_schedule` day events | The task ids of a group, by start. `[]` on other events. |
| `overMinutes` | `get_schedule` day events | The minutes by which the tasks together are longer than the group. 0 when they fit. |
| `groupId` | `get_schedule` day events | The id of the group that holds a task, else null. |

- The ids are public ids (`seriesId@YYYY-MM-DD` for an occurrence). A group
  across midnight also lists its tasks on the next day.
- For `taskIds` or `groupId` of a `find_event` hit, read its day with
  `get_schedule`.

## Make a group

`{op:"create", name:"Deep work", start:"2026-12-08T09:00",
end:"2026-12-08T12:00", isGroup:true, accepts:{areaIds:["<area id>"]}}`

Use `update` with `isGroup:true` to convert an event.
Violations give `validation` unless specified otherwise.

- Use a timed blocking span of at most 24 h. Never reserve the full day.
  A group stays `blocking`. Send `isGroup:false` to change the kind to `non_blocking` or `reference`.
  A changed day with any kind except `blocking` prevents series conversion.
- Omit `areaId`, `activityTypeId`, and `projectId`. Conversion clears all three.
- Omit `calendarId`. Groups stay on the dial. A calendar or task app link
  or a home calendar prevents conversion. Unlink owned events first.
  If a link for later reconnection remains, create a new group.
- Use `mirrorCalendarIds` to block time on other calendars.
  Each copy defaults to `busy` regardless of calendar defaults unless `mirrorStyles` overrides it
  (calendars.md §Copy styles). A series owns all group copies and needs no `calendarId`.
- Use the bare series id for `isGroup` and `accepts`.
  An occurrence id or `scope:"future"` works only for unchanged values.
- Each `accepts` list takes at most 50 visible area or activity type ids.
  An invisible or unknown id gives `not_found`.

## Time shield (`accepts`)

| Value | Meaning |
|---|---|
| absent (create), `null` | No shield. On `update`, absent keeps the rule and `null` removes it. |
| `{}` | A shield that accepts any task. A read gives `{areaIds:null, activityTypeIds:null}`. |
| `{areaIds:[…]}` | Only tasks in these areas fit. |
| `{areaIds:[…], activityTypeIds:[…]}` | A task must fit both lists. |

## Add, move and resize

A new blocking one-off fully inside a stored group joins it with a row note.
`manage_inbox` `schedule` follows the same rule.
Recurring creates, sleep blocks, and creates inside a group from the same batch get no join note.
They can still get `group_misfit` and appear as tasks.

- Partial blocking overlap gives `conflict`. The hint gives the group update that would hold the event,
  or says that the group cannot grow. If it cannot grow, offer another time.
  Otherwise ask the user to extend the group that day.
  Update the group first (occurrence id for a series), then add the event.
  For an earlier start, send the new `start` and old `end`.
  A lone `start` moves the group without a duration change. A lone `end` keeps the start.
- A group cannot grow past 24 h, to the full day, or over another group.
  A blocking event across the new edge also prevents growth.
  Partial non-blocking overlap succeeds with a row note.
- A one-off blocking `create` with `focusIntervals` that would join a stored group gives `validation`.
  Omit them or choose a time outside the group.

### Move a group

`update` and `shift` move only the group. Move its tasks in the same batch.
Omit `readOnly` tasks because they refuse shifts. Tell the user which tasks stay.
A blocking task across the new edge prevents the move.

In an atomic batch of two or more `shift` ops alone, all old target slots become free first.
Use any order, even for a full group. The new spans must not overlap.
Other events still block, even changed occurrences outside the batch.

With `partial:true` or any other op, each check uses stored positions
with earlier moves at their new times. Fully enclosed tasks and non-blocking tasks never block the group.

- **Group first.** Each blocking task at its old time must fit fully inside
  the new span or miss it entirely. This works for disjoint spans.
- **Tasks first.** Each blocking task at its new time must fit fully inside
  the old span or miss it entirely. Move the group last.
- **Order.** For overlapping spans, avoid tasks that still occupy old slots.
  Move the last task first for a later shift, the first task first for an earlier shift.
- **Neither order works.** Extend the group over both spans within the growth limits above.
  If this fails, tell the user the group cannot move there and offer another time.
  Keep the `undoToken`. In a second batch, shift tasks before the final group update.
  Undo the first call if the second fails.

Use occurrence ids for one day. For a whole series, use series ids for task series
with the same rule as the group. Use occurrence or one-off ids for other tasks.
Tell the user a task on another day stays in place and can block the move.
To move a series across days, use `update` with `start` and `end`. A `shift` cannot do this.

## Warnings

These warnings permit the write. Relay each one.

| Code | When | Do |
|---|---|---|
| `group_misfit` | A create, update, shift or Inbox `schedule` puts a task in a group whose `accepts` does not fit it. | Say what fits ("Deep focus is for Work. Gym is Health."). Offer another time or another area. |
| `left_group` | An update or shift takes a task out of its group. | Tell the user that the task left the group. |
| row `notes` | A task joins a group, an event is partly in a group, or a task would not fit the shield. | Repeat the note. |

A task that stays in the same group gets no new warning.

## To-dos (`after`)

Group `checklist` items take no time. Optional `after` names the series id of the task it follows.

`{op:"checklist", id:"<group id>", items:[{text:"Plan the day", after:null},
{text:"Pack the bag", after:"<task seriesId>"}]}`

- `after: null` puts the to-do first. An absent `after` keeps the stored
  anchor of a kept item `id`. A new item goes first.
- A new or changed anchor must name a group task or give `validation`.
  Check the occurrence or one-off day. For a bare series id, check any of the 14 days
  from today or the series start, whichever comes later.
  An occurrence id in `after` maps to its series id.
- Reads show `after` on anchored items. On non-groups, a new or changed string gives `validation`.
  `after:null` passes. A `create` drops `after`.
  `items` replaces the entire list (microtasks.md).

## Ungroup and delete

- **Ungroup, keep the event.** `{op:"update", id:"<group id>", isGroup:false}`.
  The tasks keep their kind. To-dos become plain microtasks without `after`.
  Tell the user when a blocking task then overlaps the event. The event
  keeps its `accepts` in reads, but the rule applies only to a group.
- **Delete.** A `delete_events` `delete` of a group leaves its tasks as they are.
- **Review.** A `reflect` op on a group gives `validation`. Mark the tasks.
  `review_day` `confirm` does not count a group as unmarked.

## Taxonomy effects

- A `manage_categories` `delete` updates each `accepts` for an area or type.
  `reassignToId` substitutes the new id. Omission or `null` removes the old id.
  An empty list accepts any value.
- A global edit replaces the old id with the fork (taxonomy.md §Editing globals forks them).
- Undo restores shields. A later shield change gives `stale`.

## Focus on a group

MCP has no focus op. A group that the user finishes in focus mode keeps its
planned span, so its later tasks stay its tasks. After its recorded end, focus
mode cannot pause it or skip its break.

## Day insights (`checks`)

Each `get_schedule` day has `checks`: `[{rule, severity, eventIds, message}]`,
with the muted rules and limits of the user. It is `[]` on a clear day and on
a day before today. `inbox-fit` and `energy` never come from MCP.

| `rule` | `severity` | Finds |
|---|---|---|
| `shield-misfit` | suggestion | A task does not fit the `accepts` of its group. |
| `shield-over` | warning | The tasks of a group are longer than the group. |
| `overlap` | warning | Two blocking events overlap. |
| `recurring-conflict` | warning | An overlap where one event repeats. |
| `tight-buffer` | suggestion | A gap between blocks is too short. |
| `no-break` | suggestion | A long run of work has no break. |
| `day-over` | suggestion | The planned load is above the capacity of the awake hours. |
| `sleep` | warning, suggestion | Short sleep (warning), sleep below target, or a block in sleep or wind-down time. |
| `deep-short` | idea | A deep-work block is short, or a gap splits two of them. |
| `fragmented` | idea | Many short blocks, each in a new area. |

`eventIds` are public ids, also of the day before or after (`day-over` has
none). `message` is one sentence in the language of the user. The check supplies no fix.
Use `write_events` to fix it only on request.
