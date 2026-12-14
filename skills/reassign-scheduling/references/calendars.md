# Connected calendars, sync, and event kinds

Reassign is dial-first, but a user can connect an external source and get
**two-way sync**: imported events appear on the dial, and edits to linked events
flow back to the provider. Most of this is automatic — your job is to read the
context, respect ownership, and pick the right event `kind`.

## Providers

Twelve providers can be connected. `get_schedule`'s per-event `source` and each
`provider` under `integrations` `sources` carry the key:

| `provider` | What it is | Notes |
|---|---|---|
| `google` | Google Calendar | full two-way calendar sync |
| `microsoft` | Outlook Calendar | full two-way calendar sync |
| `apple_calendar` | Apple Calendar | two-way sync through the iPhone (§Apple sources) |
| `caldav` | CalDAV (iCloud, Fastmail, Nextcloud, other CalDAV servers) | two-way calendar sync; no push, so Reassign reads changes about every 10 minutes |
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
  (inbox.md). A team can map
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
- **Kind.** A sleep or nap event is always `blocking` (§Event kinds). The
  import policy sets the `kind` of a workout or mindful event (§Import
  policies). Read the `kind`.
- **Area and type.** The AI classifier does not read a health event. A new
  health calendar gets the fixed area Self and the fixed type Recharge (or the
  user's renamed copy). When the user removed that category, the calendar gets
  none. The user can change both in the app.
- **Show on dial.** The user can turn off "Show on dial" for a health
  calendar. The day sync then paints no events from that calendar. A night
  that is not on the dial is thus not proof that no record exists.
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
- **Third-party AI clients.** An OAuth client that is not a client-bound
  Reassign app sees health events only when the user turns on
  the Health sharing for AI setting in the app. MCP cannot read or change this setting. With it on, the type label is the `name`
  of a health event: Sleep, Workout, Mindful, or Health. The label and the
  span are its only Health detail. The read drops its notes, checklist, reflect data, and
  actual times. Other event fields, such as `id`, `kind`, `source`, and
  `readOnly`, stay. With it off, health events are absent from the read, the
  load, the free slots, and `checks`. The read also hides the Health actual
  times on the user's own blocks. A `write_events` or `delete_events` op on a
  hidden health event id gets `not_found`, not `read_only`.

## Event kinds (the third axis)

Area = colour, activity type = texture (see taxonomy.md). `kind` is orthogonal
to both: it decides whether an event *occupies time*.

| kind | Occupies time? | On the dial | Use for |
|---|---|---|---|
| `blocking` (default) | yes, except a group (below) — can't overlap, eats free slots | full ring wedge | actual work/commitments the user is *doing* |
| `non_blocking` | no, except a group task (below) — may overlap anything | slim inner band | the user's own markers for a background state: fasting, on call, out of office |
| `reference` | no — hours stay free | slim outer band | things the user only *watches* or plans around: a partner's event, a kid's class, a birthday |

- Every read event carries `kind`: `"blocking"`, `"non_blocking"`, or
  `"reference"`. Set it with the `kind` field on a `write_events` create or
  update. An all-day calendar event always syncs as `reference`; a change of
  its kind is refused with `read_only`. Exception: an op that also sends
  `calendarId: null` (unlink) can change the kind, because the event is local
  after the op. This also works on a `readOnly` all-day event. The exception
  does not apply to an event that reads `allDaySpan` (§All-day events).
- `loadByArea`/`loadByActivityType`/`loadByProject` count only the events
  that take time (below). The `non_blocking` minutes that are not group tasks
  show separately as `nonBlockingLoadByArea` / `nonBlockingLoadByActivityType`
  (there is no `nonBlockingLoadByProject`). So "where did my time go" still
  accounts for a day with a long fast, and those bands do not block work.
- **reference** is see-only: never move or delete it unless the user
  explicitly asks. It takes no time, so work may go over it. Treat it as
  information, not a commitment.
- Busy time, load, planned hours, and "overbooked" count only the events that
  take time. These are the blocking events that are not groups, and the tasks
  of a group (also a `non_blocking` task). A group span takes no time, but
  free slots still treat it as busy. Any other `non_blocking` or `reference`
  event never adds time. Only two blocking events that overlap clash. See
  references/groups.md.
- **Sleep.** A timed event with `energyRole` `"sleep"`, or with no role and
  "sleep" or the word "nap" in its name, always stores `blocking`. A `kind`
  on its create or update changes nothing and gives no error. An all-day event
  is never sleep.

## All-day events

An event that reads `allDaySpan` is **one event**, also when it covers more
than one day. Other all-day events, for example a recurring series, keep the
normal series model.

- **Read.** `allDaySpan` is `{startDate, endDate, days, dayIndex}`. `endDate`
  is inclusive. `dayIndex` is the position of the read day, from 1. Each day
  of a read repeats the same bare `id`, and `start` / `end` are the hours of
  that day. Use `startDate` on `allDaySpan` for the first day.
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
  creates each new capture as a task (inbox.md §Inbox Source). A project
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
  wins and the AI is not asked.

Use these fields to explain an imported event's area, type, or kind. All-day
events stay references for all policies. A timed sleep event stays `blocking`
for all policies (§Event kinds). A policy change in the app can re-apply to
existing events in a bounded, atomic run; do not simulate it by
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
`calendars` under `integrations` `sources` first. A calendar id needs a plan with calendar sync
(the trial includes it).

- On an occurrence id, `calendarId` and `mirrorCalendarIds` fork that day: only
  the changed day gets the new home or copy set. With `scope:"future"`, they
  split the series: only the new series changes. `mirrorStyles` belongs to the
  series: on one occurrence it is `validation`, and with `scope:"future"` the
  new series takes it.
- A repeating dial-only series or a repeating group owns its copies. A changed,
  nonempty copy set on one occurrence is `validation`: "Copies of a repeating
  dial-only event belong to the whole series. Target the series id." The
  server drops a copy set that equals the current set. On one occurrence of a
  group, it ignores `mirrorCalendarIds: []`. To remove the copies, send
  `mirrorCalendarIds: []` with the bare series id.

- `calendarId` on `create`: omit it for the default calendar; `null` keeps the
  event on the dial only. A dial-only event, also a repeat, may still carry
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
- A repeat with copies needs a named home when no `defaultCalendarId` is live
  (§The `integrations` context). This rule does not apply to a group: omit
  `calendarId` on a group with copies. These ops then fail with `validation`:
  - a `create` with `recurrence`, copies, and no `calendarId`;
  - an `update` that adds `recurrence` or copies to an event with no home
    choice yet (no link, and no earlier `calendarId: null`).

  The error is "A repeating event with copies needs a named home. Send
  calendarId, or send calendarId null to keep the series on the dial only."
  A real unlink (`calendarId: null` with the bare id of an event that is not
  dial-only yet) cannot carry `mirrorCalendarIds`. Send it alone first, then
  send the copies in a second call. A `scope:"future"` update can carry
  `calendarId: null` and `mirrorCalendarIds` in one op.
- A `scope:"future"` split keeps the copies on the new series, also on a
  dial-only series. The earlier part keeps its copies too. Re-read the range
  after the edit.
- **Groups.** A group (`isGroup: true`) takes no `calendarId`, but it may have
  copies that block time on other calendars. A new group copy with no
  `mirrorStyles` entry gets `busy`. For the other calendar rules of a group,
  see references/groups.md §Make a group.

## Copy styles

A copy style sets how much a mirror copy shows. Set `mirrorStyles` when the
user asks to change a copy's privacy or details, including restoring `full`
details or returning to the calendar's default style.

| Style | Copy title | Copy notes | At the provider |
|---|---|---|---|
| `full` | the event title | the event notes | a normal event |
| `private` | "Private" | none | a private event |
| `busy` | the copy calendar's saved busy title, or "Busy" when unset | none | a private event with no reminders |

Apple Calendar sync sets no private flag. A `private` copy there still shows
only "Private" and no notes.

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
- A copy of an event that is not a group, with no entry, inherits its
  calendar's saved copy style (default `full`). `integrations` exposes it as
  `copyStyle` for writable calendars. A group copy with no entry is `busy`,
  whatever the calendar's `copyStyle`. A removed entry, or a sent `{}`,
  restores that default. To show full details on a group copy, or on a calendar
  whose default is `busy` or `private`, set that copy's entry to `full`.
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
