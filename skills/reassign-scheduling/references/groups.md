# Groups and time shields

A **group** is a timed blocking event with `isGroup: true`. It reserves a span
for related work. The span takes no time: its **tasks** take the time. A
**time shield** (`accepts`) limits the areas and activity types that a group
is for. `show_day` tags a group line `(group)`. For the busy-time rule, see
SKILL.md §Event kinds.

## Tasks

Reassign does not store a task: a timed event fully inside the group span is a
task.

- Each kind can be a task, except `reference`. A task keeps its own kind. A
  synced, imported or invited (`readOnly`) event can be a task too.
- A Health record, an all-day event and a group are never a task.
- When two groups hold one event, its `groupId` names the shorter group. The
  `taskIds` and `overMinutes` of both groups include it.
- The order of the tasks is their start time: to reorder, change the times.
- A group never clashes with its tasks. Two blocking tasks that overlap clash.
  A blocking event that crosses the edge of a group clashes with the group.
- `freeSlots` treat the group span as busy. To add work to a group, put it
  fully inside the span.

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

An `update` with `isGroup: true` makes a group of an event. Each refusal
below is a `validation` error row, except where it says other.

- **Span.** A timed blocking event only. 24 h or shorter, never the full day.
  A group stays blocking: a `kind` change to `non_blocking` or `reference` is
  `validation`. Send `isGroup: false` to change its kind. A convert of a series
  with a changed day that is not blocking is `validation` too.
- **No taxonomy.** A group takes no `areaId`, `activityTypeId` or
  `projectId`. An update with `isGroup: true` clears the stored ones.
- **No home calendar.** A group takes no `calendarId`, and stays on the dial.
  `isGroup: true` on an event with a calendar or task-app link, or a home
  calendar, gets `validation`. Unlink an owned event first. An event that
  keeps a re-link tie after an unlink cannot become a group: create a new
  group. A group can have copies: send
  `mirrorCalendarIds` to block time on other calendars. A group copy is `busy`
  unless `mirrorStyles` names a style for it. The copy style of the calendar
  does not apply (calendars.md §Copy styles). The copies of a group series
  belong to the whole series. A repeating group with copies needs no
  `calendarId`.
- **Whole series.** `isGroup` and `accepts` take the bare series id. An
  occurrence id or `scope: "future"` gets `validation`, unless the value is
  the stored one.
- **Ids.** Each `accepts` id must be an area or activity type that the user
  can see, else `not_found`. A list takes 50 ids or fewer.

## Time shield (`accepts`)

| Value | Meaning |
|---|---|
| absent (create), `null` | No shield. On `update`, absent keeps the rule and `null` removes it. |
| `{}` | A shield that accepts any task. A read gives `{areaIds:null, activityTypeIds:null}`. |
| `{areaIds:[…]}` | Only tasks in these areas fit. |
| `{areaIds:[…], activityTypeIds:[…]}` | A task must fit both lists. |

## Add, move and resize

- **Add.** A new blocking one-off event fully inside a stored group becomes
  its task. The row gets a note. `manage_inbox` `schedule` uses the same
  rule. A repeating create, a sleep block, or a create inside a group that
  the same batch makes gets no join note. It can still get `group_misfit`,
  and a read can show it as a task.
- **Partial overlap.** A blocking event that is partly in a group gets
  `conflict`. The hint gives the group update that would hold it, or says
  that the group cannot grow. If it cannot grow, offer another time. Else, ask
  the user to extend the group for that day. Update the group (the occurrence
  id for a group series), and then add the event. To grow the start, send the
  new `start` and the old `end`: a lone `start` keeps the length and moves
  the group. A lone `end` keeps the start.
- **No intervals.** A one-off blocking `create` with `focusIntervals` that
  would join a stored group gets `validation`. Send it without them, or pick
  a time outside the group.
- **Move.** An `update` or `shift` of a group moves only the group: move its
  tasks in the same batch. Each op checks the stored rows, less the rows that
  earlier ops moved, plus the new places of those rows. A task fully inside a
  group span, or a non-blocking task, never blocks the group.
  - **Group first.** Use it when each blocking task, at its old time, is fully
    inside the new span or does not overlap it. A move to a span that does
    not overlap the old one always works this way.
  - **Tasks first.** Use it when each blocking task, at its new time, is fully
    inside the old span or does not overlap it. Put the group op last.
  - **Task order.** When the old and the new span overlap, a task must not
    land on a task that did not move yet. For a later move, shift the last
    task first. For an earlier move, shift the first task first.
  - **Two calls.** When neither order works, update the group to cover the
    old and the new span. Keep its `undoToken`. Then, in one batch, shift the
    tasks, then update the group to its new span. If that call fails, undo the
    first call.
  - The cover span must be 24 h or shorter and not the full day. Another group,
    or a blocking event that crosses its edge, refuses it. Then tell the user
    that the group cannot move there, and offer another time.
  - **Tasks that stay.** A `readOnly` task refuses a shift. Leave it out, and
    tell the user which tasks stay. If a blocking one crosses the new group
    edge, the group cannot move there.
  - **Series.** For one day of a group series, use occurrence ids. For the
    whole series, move each task series that has the rule of the group by its
    series id. Move each other task by its occurrence or one-off id. A task of another day stays
    at its time and can block the move: tell the user. A `shift` cannot
    move a series to another day: send an `update` with `start` and `end`.
- **Grow.** A group cannot grow over another group, over a blocking event
  that is not fully inside it, past 24 h, or to the full day.
- A non-blocking event that is partly in a group lands, with a row note.

## Warnings

A row with one of these lands: a misfit is never a refusal. Tell the user each.

| Code | When | Do |
|---|---|---|
| `group_misfit` | A create, update, shift or Inbox `schedule` puts a task in a group whose `accepts` does not fit it. | Say what fits ("Deep focus is for Work; Gym is Health"). Offer another time or another area. |
| `left_group` | An update or shift takes a task out of its group. | Tell the user that the task left the group. |
| row `notes` | A task joins a group, an event is partly in a group, or a task would not fit the shield. | Repeat the note. |

A task that stays in the same group gets no new warning.

## To-dos (`after`)

The `checklist` of a group holds its to-dos. They take no time. An item can
carry `after`: the series id of the task that the to-do follows.

`{op:"checklist", id:"<group id>", items:[{text:"Plan the day", after:null},
{text:"Pack the bag", after:"<task seriesId>"}]}`

- `after: null` puts the to-do first. An absent `after` keeps the stored
  anchor of a kept item `id`; a new item goes first.
- A new or changed `after` must name a task of the group, else `validation`.
  The day is the occurrence day, or the day of a one-off group. On a bare
  series id, it is one of the 14 days from today, or from the series start
  when that is later. An occurrence id in `after` maps to its series id.
- A read shows `after` on each anchored item.
- A new or changed string `after` on an event that is not a group is
  `validation`. `after: null` passes. A `create` drops `after`. `items` replaces the whole list (microtasks.md).

## Ungroup and delete

- **Ungroup, keep the event.** `{op:"update", id:"<group id>", isGroup:false}`.
  The tasks keep their kind. The to-dos stay as plain microtasks (each `after`
  goes). A blocking task then overlaps the event: tell the user. The event
  keeps its `accepts` in reads, but the rule applies only to a group.
- **Delete.** A `delete_events` `delete` of a group leaves its tasks as they are.
- **Review.** A `reflect` op on a group is `validation`: reflect the tasks.
  `review_day` `confirm` does not count a group as unmarked.

## Taxonomy effects

- A `manage_categories` `delete` of an area or activity type also changes
  each `accepts`. With `reassignToId`, the new id replaces the old one. With
  `reassignToId: null`, or with no `reassignToId`, the id goes. A list with no
  id left accepts any.
- An edit of a global item forks it, and each `accepts` then names the fork
  (taxonomy.md §Editing globals forks them).
- An undo restores the rules. It is `stale` when a shield changed after the
  change.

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
none). `message` is one sentence. A check has no fix: fix it with
`write_events` only when the user asks.
