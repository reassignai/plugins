# Connected calendars, sync, and event kinds

Reassign is dial-first, but a user can connect an external source and get
**two-way sync**: imported events appear on the dial, and edits to linked events
flow back to the provider. Most of this is automatic — your job is to read the
context, respect ownership, and pick the right event `kind`.

## Providers

Eleven providers can be connected. `get_schedule`'s per-event `source` and each
`integrations.sources[].provider` carry the key:

| `provider` | What it is | Notes |
|---|---|---|
| `google` | Google Calendar | full two-way calendar sync |
| `microsoft` | Outlook Calendar | full two-way calendar sync |
| `apple_calendar` | Apple Calendar | two-way sync through the iPhone (§Apple sources) |
| `todoist` | Todoist (task app) | projects surface as calendars |
| `google_tasks` | Google Tasks (task app) | lists surface as calendars |
| `microsoft_todo` | Microsoft To Do (task app) | lists surface as calendars |
| `linear` | Linear (task app) | only issues assigned to the user, in the selected teams |
| `ticktick` | TickTick (task app) | lists surface as calendars |
| `apple_reminders` | Apple Reminders (task app) | lists surface as calendars; sync goes through the iPhone (§Apple sources) |
| `apple_health` | Apple Health | one-way, read only, through the iPhone (§Health sources) |
| `google_health` | Google Health | one-way, read only (§Health sources) |

A provider "project" or list (a Todoist project, a TickTick list) is not a
Reassign project (`projectId`), but each list can feed a Reassign project. Keep
the two meanings apart when you talk to the user.

The rules below are provider-agnostic. Task apps share these behaviors:

- **A task-linked event is a one-off.** Reassign does not translate a local
  recurrence into a provider series. Todoist, TickTick, and Apple Reminders
  store a date and a time. Google Tasks, Microsoft To Do, and Linear store a
  date only; the time and the length live only in Reassign.
- **Task completion.** A reflect mark on a task-linked event mirrors to the
  task's lifecycle: `kept` completes the task, `skipped` reopens it. See
  references/reflection.md. A read event has `taskDone: true` when its linked
  task (or the task of its series) is closed. This can be true with no
  `reflect` mark, for example after "Mark task as done" in the app.
- **One rule places a task.** A task with no date, or with a date only, lands
  in the Inbox. A task with a date and a time (Todoist, TickTick, Apple
  Reminders) goes on the dial at that time. Undated tasks are
  imported only when the user turns that on for the list or team. A new Apple
  Reminders list has it on by default. The due date
  becomes the item's `plannedDate` (a due + later deadline becomes its
  `plannedDate`…`plannedUntil` window).
- **Title, notes, due date, and completion sync both ways**, with these
  differences for the planned date of an Inbox item:
  - Every task app: a `manage_inbox` `update` of `plannedDate` or
    `plannedUntil` writes back to the task app.
  - A recurring task: the date is provider-owned. An update of it is refused
    with `read_only` (not an access problem; do not offer an upgrade). The
    user changes the date in the task app.
- **Priority syncs both ways** (0 none to 4 urgent) with Todoist, TickTick,
  Linear, and Microsoft To Do. Google Tasks and Apple Reminders do not sync a
  priority. A remote change since the last sync wins: Reassign does not
  overwrite a priority that changed in the task app.
- **A list feeds a project.** Each synced task list or Linear project feeds a
  Reassign project. A new imported item takes that project, and its area when
  the project has one.
- **A project change moves the task.** A project change on a task-linked
  Inbox item moves the task in the same account. The task stays when its list
  (or Linear project) already feeds the new project. Else it goes to the one
  list of that project for that account. When 2 or more lists feed it, it goes
  to the "New tasks go to" list of the project. A Linear issue goes to the one
  open Linear project of its team that feeds the new project. Todoist,
  TickTick, Google Tasks, and Apple Reminders move the task natively; Microsoft
  To Do recreates it in the new list.
  - Any other case fails with `read_only` and a reason, for example
    `This project has no <Provider> list for this account.`,
    `This project has 2 or more <Provider> lists. Set "New tasks go to" in project settings.`,
    `<Provider> tasks cannot move to another project.`, or
    `This project has no Linear project for the <team> team.`, or
    `This project has 2 or more Linear projects for the <team> team. Unlink one.`
  - A `write_events` project change on a placed task-linked event that needs
    a move fails with `read_only`:
    `A scheduled task keeps the project of its list. Change the project in the Inbox.`
  - The server never refuses `projectId: null` (no project). This `read_only`
    is not an access problem: relay the reason, and do not offer an upgrade.
- **Place and move write the slot back.** A `schedule` or a move of a linked
  block writes its date to the task app. Todoist, TickTick, and Apple
  Reminders also get the time. A recurring block, and a second work session of
  a task, write no date. A place or a move never completes the task.
- **The task app moves the block.** A new date or time in the app moves the
  block there. A cleared time (a date-only app: a cleared date) sends the task
  to the Inbox. A date-only app keeps the time and the length of the block.
- **TickTick limits.** The TickTick API cannot reopen a task, so a `skipped`
  mark does not reopen it; the user reopens it in TickTick. A recurring
  TickTick task cannot lose its dates from Reassign: complete it or change its
  schedule in TickTick. Completed TickTick history cannot change the current
  task.
- **Linear limits.** A task delete moves a Linear issue to the Linear trash
  (references/backlog.md). A team can map
  estimate points to hours. The user sets this in the app, and the Inbox
  duration then follows the estimate. `get_schedule` does not show it.

## Apple sources

The Reassign iPhone app syncs `apple_calendar`, `apple_reminders`, and
`apple_health`. One iPhone syncs each provider. The source `account` is the
device name.

- **Delivery is later.** The server stores a write at once and gives it to the
  iPhone. The change reaches Apple when the iPhone syncs. Do not tell the user
  that it is in Apple Calendar or Reminders yet.
- **No iPhone.** When no iPhone syncs a source, an op that names its calendar
  as a new `calendarId` or copy fails with `read_only`. Tell the user to open
  the Reassign app on the iPhone. The `integrations` read can still show
  `writable: true` on that calendar. `defaultCalendarId` is absent for it.
- **Inbox with no iPhone.** A `capture` that names that Reminders list fails
  with `validation`. A `capture` with no `calendarId` stays in Reassign only, so
  do not report a task.
- **Not writable.** Birthday and subscribed calendars are never writable.

## Health sources

`apple_health` and `google_health` paint sleep, workouts, and mindful sessions
as events. The three calendars are Sleep, Workouts, and Mindful.

- **Read only.** A health event has `readOnly: true`, and no health calendar is
  writable. Do not edit, move, delete, or unlink it (`calendarId: null`). A
  `checklist` op and a past-day `reflect` mark stay allowed. To change the
  record, the user goes to Apple Health or Google Health. MCP cannot connect a
  health source.
- **Kind.** The calendar's import policy sets the `kind` of a health event
  (§Import policies). Read the `kind`. Do not assume `non_blocking` for a night.
- **Area and type.** The AI classifier does not read a health event. A new
  health calendar gets the fixed area Self and the fixed type Recharge (or the
  user's renamed copy). When the user removed that category, the calendar gets
  none. The user can change both in the app.
- **Show on dial.** The user can turn off "Show on dial" for a health
  calendar. The day sync then paints no events from that calendar. A night
  that is not on the dial is thus not proof that no record exists.
- **AI share (`healthAiShare`).** Reassign treats this MCP connection as a
  third-party AI client. The user's `healthAiShare` opt-in sets which health
  data the tools return. It is off by default. Only the user can change it,
  in the Reassign app. No MCP tool changes it.
  - **Off.** The results leave out each health event. This applies to the
    `get_schedule` days, the load, `freeSlots`, the Day insights `checks`,
    `find_event`, `show_day`, and the `energy` report. A write op that names a
    health event gets `not_found`. A `clear` skips health events.
  - **Off, on the user's own block.** The result removes the actual times that
    a health source wrote (reflection.md §Health actual times).
  - **On.** A health event shows its type as its `name` (Sleep, Workout,
    Mindful, or Health) and its span. The result removes its `notes`,
    `checklist`, reflect status, and actual times.
  - **Moments.** A health moment entry never shows, also with the opt-in.
  - **What to tell the user.** A day with no health events is not proof that
    no record exists. A free slot can cover a hidden health event. Do not say
    that a night or a workout is missing. Say that the health data is not
    shared with AI, and that the user can share it in the app.
- **Score.** A health event that is not `reference` counts in the day adherence,
  like any other event. An unmarked one counts as kept.
- **Past days change.** A health record paints yesterday, today, or a day in the
  last 14 days. A past day can therefore get new events later. Re-read it.
- **One record, one block.** A record with a clear match on a planned block does
  not paint a second event. The block can get actual times
  (reflection.md §Health actual times). An unclear match paints its own event,
  so a health event can sit next to a planned block.
- **Stage totals.** The `notes` of a painted night can hold sleep stage totals.
  Do not interpret them as a diagnosis.

## Event kinds (the third axis)

Area = colour, activity type = texture (see taxonomy.md). `kind` is orthogonal
to both: it decides whether an event *occupies time*.

| kind | Occupies time? | On the dial | Use for |
|---|---|---|---|
| `blocking` (default) | yes — can't overlap, eats free slots | full ring wedge | actual work/commitments the user is *doing* |
| `non_blocking` | no — may overlap anything | slim inner band | the user's own markers for a background state: fasting, on call, out of office |
| `reference` | no — hours stay free | slim outer band | things the user only *watches* or plans around: a partner's event, a kid's class, a birthday |

- Every read event carries `kind`: `"blocking"`, `"non_blocking"`, or
  `"reference"`. Set it with the `kind` field on a `write_events` create or
  update. An all-day calendar event always syncs as `reference`; a change of
  its kind is refused with `read_only`. Exception: an op that also sends
  `calendarId: null` (unlink) can change the kind, because the event is local
  after the op. This also works on a `readOnly` all-day event. The exception
  does not apply to an event that reads `allDaySpan` (§All-day events).
- `loadByArea`/`loadByActivityType`/`loadByProject` count the blocking events
  that are not groups, plus the tasks of groups. The free-slot math does not
  count other non-blocking minutes. When present, those minutes show
  separately as `nonBlockingLoadByArea` / `nonBlockingLoadByActivityType`
  (there is no `nonBlockingLoadByProject`). These two fields leave out the
  tasks of groups, so no minute counts twice. So "where did my time go" still
  accounts for a day with a long fast, and those bands do not block work.
- **reference** is see-only: never move or delete it unless the user
  explicitly asks. It takes no time, so work may go over it. Treat it as
  information, not a commitment.
- Busy time, load and "overbooked" count the blocking events that are not
  groups, plus the tasks of groups (§Groups and time shields). A `reference`
  event, or a `non_blocking` event that is not a group task, never adds time
  and never clashes.

## Groups and time shields

A group is a timed blocking event with `isGroup: true`. It is only a layer, and a
reservation in time, not time spent. Its span takes no time. An empty group
takes no time. A group stays on the dial only: it has no calendar link,
`calendarId` or `mirrorCalendarIds`.

| Field | Where | Meaning |
|---|---|---|
| `isGroup` | every event | `true` = a group |
| `taskIds` | `get_schedule` day event | the tasks: the timed events fully inside the group, by start. A `reference` event, a health record, an all-day event and a group are never a task |
| `groupId` | `get_schedule` day event | the group of a task, else `null` |
| `overMinutes` | `get_schedule` day event | the task time past the end of the group |
| `accepts` | every event | the time shield: `{areaIds, activityTypeIds}`; `null` or an empty list accepts any |

- **Busy time.** For "how busy am I", load and "overbooked", count the
  blocking events that are not groups, plus the tasks of each group. Never
  count the span of a group. The tasks are the real time, also a
  `non_blocking` task. `loadBy*` count this way. `freeSlots` still treats a
  group span as busy for a new blocking event.
- **A task keeps its kind.** A group never changes the kind of a task: not
  when the task joins, and not when the group goes away.
- **Layer only.** A group has no area, activity type, or project. A
  `write_events` create or update that sets one on a group fails with
  `validation`. An update that makes an event a group clears its area,
  activity type, project, and energy role.
- **A new event inside a group.** A new event that fits fully inside a group
  becomes one of its tasks. `write_events` create and `manage_inbox`
  `schedule` both do this. For a blocking one-off event that is not sleep,
  the row has a note. A `non_blocking` event or a series gets no note.
- **Clashes.** A group does not clash with a blocking event fully inside it.
  Two blocking tasks of one group that overlap clash. The hint of a refusal
  names the other blocking event.
- **A blocking event that partly overlaps a group.** It crosses the group
  edge, so it is refused. A `non_blocking` event can cross the edge, and
  its row gets a note. The group does not extend by itself. Ask the user whether to
  extend the group for that day. With a yes, update the group's `start` or
  `end` with `write_events`, then add the event. For a repeating group,
  update the occurrence id (`<seriesId>@YYYY-MM-DD`). The group cannot grow
  over another group or a blocking event, or past 24 hours. Otherwise offer
  another time.
- **Move a group.** An `update` or `shift` of a group moves only the group.
  Shift its tasks too, in the same batch.
- **Time shield.** `accepts` lists the areas and activity types that belong
  in the group. When an event does not fit, warn the user. Say what fits
  ("Deep focus is for Work; Gym is Health"). Offer another time or another
  area. Never put a misfit in a group in silence.
- **The misfit warning.** A misfit write still lands. The echo has
  `warnings:["group_misfit"]`, and the day `checks` show the misfit. Repeat
  the warning to the user. `left_group` marks a write that took a task out of
  its group.
- **Write notes.** A `write_events` result row or a `manage_inbox` `schedule`
  row can have `notes`. A note says that an event is now a task of a group,
  that it partly overlaps a group, or that it is a time shield misfit. Tell
  the user each note.
- **Order.** The order of tasks in a group is their start time. To reorder,
  re-time the tasks.
- **To-dos.** The `checklist` of a group holds its to-dos. They take no time.
  An item can carry `after`, the series id of the task it follows. No `after`
  places it before the first task. On the `checklist` op, `after` sets the
  anchor and `null` puts the to-do first. A kept item `id` with no `after`
  keeps its anchor. `after` must name a task of the group, else the row
  fails with `validation`. `after` on an event that is not a group fails too.
- **Reflect.** A group takes no `reflect` mark (`validation`). Mark its
  tasks. The `review_day` warning about unmarked events skips groups.
- **Ungroup.** `write_events` `update` with `isGroup: false` turns the group
  off and keeps the event. Its to-dos stay as plain steps. A `delete_events`
  delete of the whole group removes the event. Neither changes a task. A
  blocking task can then overlap the event that stays. `isGroup` and
  `accepts` belong to the whole series.
- **Sync.** A group never syncs to a calendar. A create or update with
  `isGroup: true` and a `calendarId` or `mirrorCalendarIds` is refused.

## All-day events

An event that reads `allDaySpan` is **one event**, also when it covers more
than one day. Other all-day events, for example a recurring series, keep the
normal series model.

- **Read.** `allDaySpan` is `{startDate, endDate, days, dayIndex}`. `endDate`
  is inclusive. `dayIndex` is the position of the read day, from 1. Each day
  of a read repeats the same bare `id`, and `start` / `end` are the hours of
  that day. Use `allDaySpan.startDate` for the first day.
- **Ids.** Use the bare id. The server refuses an occurrence id
  `id@YYYY-MM-DD`. A change applies to all of the days. A new `start` on an
  `update` sets the new first day, so do not send back the `start` of a later
  day unless the user wants to move the event.
- **Kind.** The event is always `reference`, also with no calendar link. The
  server refuses a kind change with `read_only`. On an event with no link, a
  kind change passes when the same op adds `recurrence` or sets timed hours.
- **Hours.** A linked event keeps its hours. New hours fail with `validation`.
- **Delete.** A `delete` of an imported event removes it from the dial only.
  The result has `notice`: the event stays in the calendar. Tell the user.
- **Repeat.** An `update` that adds `recurrence` to a linked event repeats it
  in Reassign only. The result has `notice`: the calendar event does not
  repeat.
- **Clear.** `clear` leaves an event of more than one day in place. The result
  has `skippedMultiDay` (a count) and `notice`. To remove the event, `delete`
  its bare id.

## The `integrations` context

`get_schedule` includes `integrations` when the account has source records,
including disconnected sources. Its absence means no sources are configured;
check each source's `status` before describing sync as active. Shape:

- `aiClassify` (bool) — whether the AI classifier runs over imported events.
  When off, AI exclusion/classification does not run; provider facts and the
  fixed per-calendar values still apply.
- `aiRules` (string, optional) — the compiled "AI memory layer": the user's raw
  guidance (account-wide context + every per-calendar instruction) already
  compiled into one contradiction-free ruleset that the classifier reads. Absent
  when nothing has been compiled yet.
- `aiRuleWarnings` (optional) — up to 20 `{code, field, name}` entries for
  explicit taxonomy references in `aiRules` that cannot resolve against the
  user's visible categories. `code` is `missing_taxonomy_reference` or
  `ambiguous_taxonomy_reference`; `field` is `area` or `activityType`. Use the
  warning to explain a missing or unclear category and help the user resolve
  it. The warnings do not rewrite rules or categories. They check explicit
  quoted/labeled references and `set Area to …` clauses; no warnings does not
  certify arbitrary prose rules. Omitted with `includeLookups:false`.
- `defaultCalendarId` (optional) — the calendar new dial events publish to
  by default. Absent if the user has not set one, if the calendar is not
  writable or is gone, or if its source is not `connected`. Also absent if no
  iPhone syncs its Apple source. The read and the write use the same rule, so a default that the read shows is a valid write
  target. This rule also applies to the home rule of series copies
  (§Calendar targets).
  It is also the default Source of a new Inbox item: a task list default
  creates each new capture as a task (references/backlog.md §Inbox Source). A project
  default list ("New tasks go to") wins over `defaultCalendarId` for an item
  with that `projectId`. get_schedule does not show a project default list.
- `sources[]` — one per connected account: `provider`, `status`
  (`connected` is the only one that syncs; also `disconnected`, `error`,
  `pending`, `revoked`), `account` (the account name at the provider, often an
  email), and `calendars[]`. Use `account` to tell apart two calendars with the
  same name. On `revoked`, the user must reconnect the account in the app.
  MCP cannot reconnect it.
- Each calendar: `id`, `name`, `writable`, an optional `timezone` (the
  provider zone of the calendar, information only: every span uses the
  top-level `timezone`), and the import policy (below). A writable calendar of
  a calendar source (not a task list) also has `copyStyle`: the default style
  of copies on it (§Copy styles). With `copyStyle: "busy"`, `busyCopyTitle`
  gives the copy title. A `null` title means "Busy". A valid `calendarId` is
  `writable` **and** on a `connected` source. An Apple source also needs an
  iPhone (§Apple sources). The `writable` flag does not
  check the source `status`. A write to a calendar on a source that is not
  connected fails with `read_only`.
- **An unreadable calendar.** A calendar can stay listed after the user loses
  read access, for example when its owner removes the share. After repeated
  read failures over 24 hours, sync stops and `writable` is `false`. An op that
  targets it fails with `read_only`. Sync starts again when a read succeeds. The
  read has no separate flag for this state, so relay the `read_only` message.

Use the visible facts to explain where new events sync (`defaultCalendarId`)
or why a source is not importing (`status` ≠ connected). A source entry alone
does not establish that sync is active.

## Import policies

Each calendar has one policy for each of three values of an imported event:

```json
{
  "area": { "mode": "fixed", "areaId": "a1" },
  "activityType": { "mode": "automatic" },
  "kind": { "mode": "fixed", "kind": "non_blocking" }
}
```

- `area`: `{mode:"automatic"}` or `{mode:"fixed", areaId}`.
- `activityType`: `{mode:"automatic"}`, `{mode:"fixed", activityTypeId}`, or
  `{mode:"none"}`.
- `kind`: `{mode:"automatic"}` or `{mode:"fixed", kind}`.
- `automatic` means that the AI classifier picks the value. A fixed value
  always wins and the AI is not asked.

Use these fields to explain an imported event's area, type, or kind. All-day
events stay references for all policies. A policy change in the app can
re-apply to existing events in a bounded, atomic run; do not simulate it by
rewriting every event from chat, and do not assume that a change rewrote all
historical occurrences. MCP cannot change a policy, the per-calendar AI rules,
the mirror setting, the default copy style, or the busy title. Direct the user
to the calendar settings in the app. Do not invent other policy fields; the
exposed compiled guidance is `aiRules`.

## Per-event sync fields

On each event in `get_schedule` / `find_event`:

- `source` — `"reassign"` for a native event, else the provider key.
- `calendarId` — the home calendar. Absent means the default calendar; `null`
  means the event is on the dial only. `mirrorCalendarIds` lists the one-way
  copy calendars, omitted when none. `mirrorStyles` maps a copy calendar id to
  its copy style (`full`, `private` or `busy`), omitted when none. These ids do
  not by themselves prove that remote delivery has finished. Look up a
  calendar's name in `integrations`. Changed recurring occurrences inherit the
  series' calendar, mirrors, and copy styles unless the occurrence has its own
  calendar.
- `homePending: true` — a move to the shown `calendarId` is not done yet.
  `source` still shows the provider of the current home.
- `readOnly: true` — the event is from a calendar the user **does not own**, or
  from a health source. **Never edit, move, or delete it** via
  `write_events`/`delete_events`. `update` (except `calendarId: null`), `shift`,
  and `delete` refuse it, and `clear` skips it. A `checklist` op, a `reflect`
  mark on a past day, and an `update` that changes only `mirrorCalendarIds` and
  `mirrorStyles` (no `scope:"future"`) are allowed. That update may send back
  the current `calendarId`; a new home is `read_only`. Surface it as context and direct the user to
  the owner's calendar, or to the health app for a health event. For a local
  event that the user can edit, see `calendarId: null` in §Calendar targets
  (not for a health event).
- `meeting {url, label}` and `location {text, url?}` — present when the
  provider gives them.
- `warning` — a start time that a DST change skips.

## Sync happens automatically on write

There is **no separate sync tool**. When the user has a calendar connected:

- Creating or editing a calendar-linked event — or any event created under the
  `defaultCalendarId` — via `write_events` **pushes the change
  to the provider**, exactly like editing on the dial.
- Deleting a linked event via `delete_events` removes it from the provider too.
- This includes recurring series: whole-series, one-occurrence, and
  `scope:"future"` edits propagate the matching change to the provider's series.
- On a date with two occurrences of one imported series, `seriesId@YYYY-MM-DD`
  is refused. Use the `id` of the changed occurrence from a read.
- When a provider deletes a past one-off that has a reflect mark or a confirmed
  day review, Reassign keeps the block on the dial. The block loses its link.

So plan and edit normally — don't warn the user about "also updating the
provider" unless it matters; do confirm before destructive edits as usual, and
surface the `undoToken`.

## Calendar targets — set them only on request

A created or edited event already follows the user's default calendar. Set a
target only when the user names a calendar, and resolve its id from
`integrations.sources[].calendars[]` first. A calendar id needs a plan with calendar sync
(the trial includes it).

- On an occurrence id, `calendarId` and `mirrorCalendarIds` fork that day: only
  the changed day gets the new home or copy set. With `scope:"future"`, they
  split the series: only the new series changes. `mirrorStyles` belongs to the
  series: on one occurrence it is `validation`, and with `scope:"future"` the
  new series takes it.

- `calendarId` on `create`: omit it for the default calendar; `null` keeps the
  event on the dial only. A one-off with `calendarId: null` may still carry
  `mirrorCalendarIds`.
- `calendarId` on `update`: a calendar id moves the event to that calendar.
  Omit it to keep the current home.
- `calendarId: null` on `update` with a bare id unlinks the whole series. It
  deletes the home link and every mirror copy, and keeps the dial
  block. The same op may also carry `start`, `end`, `name`, `notes`, `areaId`,
  `activityTypeId`, `projectId`, `priority`, and `kind`; the server applies
  them first, in one transaction. `mirrorCalendarIds`, `mirrorStyles`,
  `recurrence`, `recurrenceEnd`, `sourceUrl`, and `focusIntervals` with
  `calendarId: null` are a `validation` error. On an event that is already
  dial-only, the server ignores `calendarId: null`, and the other fields apply
  as a normal `update`.
  Send `mirrorCalendarIds: []` to remove its copies.
- When a read shows no `calendarId` and no copies, the event has no calendar
  link yet. `calendarId: null` then stores the dial-only choice, so a later
  edit does not publish it to the default calendar. The raw id of a changed
  occurrence with no link is `validation`: send the bare series id.
- `calendarId: null` with an occurrence id, or with `scope:"future"`, puts only
  the new row on the dial only. The rest of the series keeps its calendar. A
  day that has its own calendar event is `validation`: send the bare series id
  to unlink it.
- `calendarId: null` also works on a `readOnly` event. Do not send it on a
  health event (§Health sources). The owner's event gets
  no delete and does not change. The provider deletes the copies of the event.
  The dial keeps a local event that the user can edit. It no longer gets the
  owner's changes. Send it only when the user asks for a local event. The op
  may carry the same edit fields as any unlink; the readOnly gate skips them.
- `mirrorCalendarIds` **replaces** the copy set; `[]` clears it. It must not
  contain the home `calendarId`. The server checks only the ids that the op
  adds: each must be a connected, writable calendar that is not a task list.
  An id already on the event may stay, also when its calendar is read-only or
  disconnected now. An op that adds no copy id, no new or changed copy style,
  and no new `calendarId` needs no plan with calendar sync.
- Errors of a calendar target: an unknown calendar id is `not_found`. A
  read-only, disconnected, unreadable, or gone calendar is `read_only`. An
  Apple calendar that no iPhone syncs is also `read_only`. These are
  `validation`: a task list as a copy, a repeated copy id, or the home id in
  the copies. A `mirrorStyles` key that is not a copy is also `validation`.
  Without calendar sync in the plan, an op that needs it fails with `permission`.
- Copies of a series need a home calendar. These ops fail with `validation`:
  - a `create` with `recurrence`, `calendarId: null`, and a nonempty
    `mirrorCalendarIds`;
  - an `update` that adds `recurrence` to a dial-only event with copies;
  - an `update` that adds copies to a dial-only series.

  The `create` case always fails. The two `update` cases pass when the event
  was on a calendar before and the user then unlinked it. A read does not show
  this, so send the op.

  An omitted `calendarId` on `create`, or an absent home on `update`, means the
  default calendar. It counts as no home when the user has no default calendar,
  or when the default is on a source that is not `connected`, or on an Apple
  source that no iPhone syncs. On the error
  "Copies of a series need a home calendar", set a `calendarId` or remove the
  copies.
- A `scope:"future"` edit of a dial-only series gives the new series no
  copies. The earlier part keeps its copies. A tail that the edit makes a
  one-off with `recurrence:null` keeps its copies. Re-read the range after the
  edit.

## Copy styles

A copy style sets how much a mirror copy shows. Set `mirrorStyles` when the
user asks to change a copy's privacy or details, including restoring `full`
details or returning to the calendar's default style.

| Style | Copy title | Copy notes | At the provider |
|---|---|---|---|
| `full` | the event title | the event notes | a normal event |
| `private` | the event title | the event notes | a private event |
| `busy` | the copy calendar's saved busy title, or "Busy" when unset | none | a private event with no reminders |

Apple Calendar sync sets no private flag. A `private` copy on an Apple calendar
shows its title and notes to anyone who can read that calendar. Use `busy` to
hide them there.

For `private` and `busy` copies, a `blocking` event shows as busy; a
`non_blocking` or `reference` event shows as free. This free/busy rule does
not apply to `full` copies.

`integrations` exposes `busyCopyTitle` only when the calendar's default
`copyStyle` is `busy`. If an event overrides a `full` or `private` calendar
to `busy`, its saved busy title still applies but is not exposed by MCP.
Do not infer "Busy" from an omitted `busyCopyTitle`.

- `mirrorStyles` on `create` or `update` maps a copy calendar id to a style.
  On `update`, it **replaces** the map; `{}` clears all event overrides. Read
  the current map and preserve other entries when changing just one copy.
  It takes the bare series id or `scope:"future"`, not one occurrence.
- Each key must be in the `mirrorCalendarIds` that the op leaves on the
  event, else the op fails with `validation`. On `update` without
  `mirrorCalendarIds`, the current copy set counts.
- A copy without an entry inherits its calendar's saved copy style (default
  `full`), exposed as `copyStyle` in `integrations` for writable calendars.
  Removing an entry restores that default; to show full details on a calendar
  whose default is `busy` or `private`, set that copy's entry to `full` explicitly.
- A new or changed style needs a plan with calendar sync. A removed style needs no such plan.
- A style changes only the copy. The home event keeps all its details.

## Mirroring / moving between calendars

A connected event can be **mirrored** across calendars (it appears on more than
one), and the user can **move** an event from one calendar to another. From the
skill's side this reduces to the rules above:

- A mirrored copy you don't own reads as `readOnly` — leave it, unless the
  user asks for a local event (§Calendar targets). An owned event
  lists its copies in `mirrorCalendarIds`; editing it propagates to every copy,
  so you needn't touch the copies.
- A calendar can also mirror its imported events on its own. The app sets this
  per calendar: off, always, or an AI choice. A task list never mirrors and is
  never a mirror target. MCP does not show or change this setting.
- Move an owned event between the user's own calendars with `calendarId` on
  `update`, only after you confirm the destination id from `integrations`.

When in doubt about a connected-calendar action, read `integrations` first and
explain what you see rather than guessing — ownership and provider state decide
what's safe to touch.
