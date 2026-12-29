# Connected calendars, sync, and event kinds

Imports appear on the dial. With two-way sync, edits return to the provider.
Read the context, check ownership, and choose the event `kind`.

## Providers

`get_schedule` uses these 12 keys in event `source` and in `provider`
under `integrations` → `sources`.

| `provider` | What it is | Notes |
|---|---|---|
| `google` | Google Calendar | full two-way calendar sync |
| `microsoft` | Outlook Calendar | full two-way calendar sync |
| `apple_calendar` | Apple Calendar | two-way sync through the iPhone (§Apple sources) |
| `caldav` | CalDAV (iCloud, Fastmail, Nextcloud, other CalDAV servers) | Two-way sync without push. Reassign reads changes about every 10 minutes. |
| `todoist` | Todoist (task app) | projects surface as calendars |
| `google_tasks` | Google Tasks (task app) | lists surface as calendars |
| `microsoft_todo` | Microsoft To Do (task app) | lists surface as calendars |
| `linear` | Linear (task app) | only issues assigned to the user, in the selected teams |
| `ticktick` | TickTick (task app) | lists surface as calendars |
| `apple_reminders` | Apple Reminders (task app) | Lists appear as calendars. Sync uses the iPhone (§Apple sources) |
| `apple_health` | Apple Health | one-way, read only, through the iPhone (§Health sources) |
| `google_health` | Google Health | one-way, read only (§Health sources) |

Distinguish provider lists and projects from Reassign projects (`projectId`) for the user.
Each synced task list or Linear project feeds a Reassign project.
New imports take that project and its area if present.

### Task sync

A task-linked event is a one-off. Reassign never converts a local repeat into a provider series.
Todoist, TickTick, and Apple Reminders store dates and times.
Google Tasks, Microsoft To Do, and Linear store only dates.
For those three, Reassign alone stores time and duration.

- **Import.** Tasks with a date and time go on the dial at that time.
  Date-only and undated tasks enter the Inbox. Undated tasks arrive only when the user turns that on
  for the list or team. A new Apple Reminders list has it on by default.
  The due date sets `plannedDate`. A later deadline sets `plannedUntil`.
- **Updates.** Title, notes, due date, and completion sync both ways.
  In each task app, `manage_inbox` `update` writes `plannedDate` or `plannedUntil` back to the linked task.
  The provider controls recurring dates. Changes give `read_only`.
  Direct the user to the task app. Never suggest an upgrade.
- **Completion.** A closed linked task on the event or series gives `taskDone:true`
  even without `reflect`. The app action "Mark task as done" can cause this.
  See reflection.md §Linked tasks for `kept`, `skipped`, and `changed`.
- **Priority.** Todoist, TickTick, Linear, and Microsoft To Do sync priority both ways
  (0 none to 4 urgent). Google Tasks and Apple Reminders do not.
  A remote change since the last sync wins.
- **Project changes.** A project change on a linked Inbox item moves the task in the same account.
  The task stays in its list or Linear project if that already feeds the new project.
  Otherwise it moves to the project's sole list for that account.
  With 2 or more lists, it moves to the project's "Create tasks in" list.
  A Linear issue moves to the one open Linear project of its team that feeds the new project.
  Todoist, TickTick, Google Tasks, and Apple Reminders move tasks directly.
  Microsoft To Do recreates the task in the new list.
- **Project refusals.** Other moves give `read_only` with a reason in the user's language.
  Possible messages include
    `This project has no <Provider> list for this account.`,
    `This project has 2 or more <Provider> lists. Choose a list under “Create tasks in” in project settings.`,
    `<Provider> tasks cannot move to another project.`,
    `This project has no Linear project for the <team> team.`, or
    `This project has 2 or more Linear projects for the <team> team. Move one to its own project.`
- A `write_events` project change that requires a task move on a placed event gives `read_only`.
    `A scheduled activity keeps the project of its list. Change the project in the Inbox.`
- The server always accepts `projectId:null` to clear the project.
  A project move refusal does not indicate an access problem. Relay the reason. Never suggest an upgrade.
- **Placement.** `schedule` and moves send the date to the task app.
  Todoist, TickTick, and Apple Reminders also get the time.
  Recurring blocks and second work sessions for a task send no date.
  Neither placement nor movement completes a task.
- **Remote edits.** A new provider date or time moves the block.
  A date-only app preserves time and length. Removal of the time
  (or date in a date-only app) returns the task to the Inbox.
- **TickTick.** The API cannot reopen a task, even after `skipped`.
  The user reopens it in TickTick. Reassign cannot remove dates from a recurring TickTick task.
  Complete it or change its schedule in TickTick. Completed history cannot change the current task.
- **Linear.** Task deletion sends the issue to the Linear trash (inbox.md).
  The user can map team estimate points to hours in the app.
  Inbox duration then follows the estimate. `get_schedule` omits the map.

## Remove an account

Only the user can remove an account in the app.
Removal deletes imported events and items, and the copies of those events on other calendars.
It keeps events the user made in Reassign. Calendar accounts cannot keep imports.
For Todoist, TickTick, Google Tasks, and Microsoft To Do, the app can keep the imported activities.
Those activities lose their links and show `source:"reassign"`. Kept recurring tasks no longer repeat.

## Apple sources

The Reassign iPhone app syncs `apple_calendar`, `apple_reminders`, and
`apple_health`. One iPhone syncs each provider. The source `account` is the
device name.

- **Delivery.** The server stores writes immediately. Apple receives them when the iPhone syncs.
  Do not claim delivery to Apple Calendar or Reminders yet.
- **No iPhone.** Without a phone to sync the source, a new `calendarId` or copy
  target gives `read_only` even if `integrations` shows `writable:true`.
  `defaultCalendarId` omits it. Tell the user to open Reassign on the iPhone.
  A `capture` for that Reminders list gives `validation`.
  Without `calendarId`, the capture stays local. Never report a task.
- **Restrictions.** Birthday and subscribed calendars never permit writes.

## Health sources

`apple_health` and `google_health` paint sleep, workouts, and mindful sessions
as events. The three calendars are Sleep, Workouts, and Mindful.

- Health calendars never permit writes. Never edit, move, delete, or unlink
  (`calendarId:null`) a `readOnly:true` health event.
  A `checklist` op and past `reflect` mark remain valid.
  Direct the user to Apple Health or Google Health for changes.
  MCP cannot connect a health source.
- Sleep and naps always use `blocking` (§Event kinds (the third axis)).
  Read `kind` for workouts and mindful events (§Import policies).
- AI never reads a health event for classification. New calendars use fixed Self and Recharge
  for area and type, or the user's renamed copies. A removed category leaves no value.
  The user can change both in the app.
- If the user disables "Show on dial" for a calendar, day sync omits its events.
  An absent night proves nothing about the record.
- Each health event except `reference` counts toward adherence. Unmarked events count as kept.
- Reread past days. Health can add events today, yesterday, or within the last 14 days.
  A clear match can add actual times to the planned block without a duplicate
  (reflection.md §Health actual times). An unclear match creates a separate event beside the plan.
- Night `notes` can include sleep stage totals. Never interpret them as a diagnosis.

A third-party AI client means an OAuth client other than a client-bound Reassign app.
It sees health events only if the user enables Health sharing with AI in the app.
MCP cannot read or change this setting.

- **On.** The only Health details are the span and a type label in the user's language
  as `name` (Sleep, Workout, Mindful, or Health). Reads omit notes, checklist,
  reflection data, and actual times for these events. Other fields such as
  `id`, `kind`, `source`, and `readOnly` remain.
- **Off.** Reads, load, free slots, and `checks` exclude health events.
  Reads also hide Health actual times on the user's own blocks.
  A `write_events` or `delete_events` op on a hidden health id gives `not_found` instead of `read_only`.

## Event kinds (the third axis)

Each event has a `kind` independent of area color and activity type pattern (taxonomy.md).
Set `kind` on `write_events` create/update or `manage_inbox` capture/update.

| `kind` | Dial | Use |
|---|---|---|
| `blocking` (default) | Full ring wedge | Work or commitments that prevent unrelated work, even sleep, meals, or travel |
| `non_blocking` | Slim inner band | The user's own background state, such as a fast, on call, or out of office |
| `reference` | Slim outer band | Another person's time or a marker, such as a class or birthday |

- Only overlapping blocking events clash. A group never clashes with its tasks (groups.md).
  Both other kinds can overlap anything. A reference only supplies information.
  Never move or delete one without an explicit request.
- Count blocking events other than groups and all group tasks, even `non_blocking` tasks,
  for busy time, planned hours, overbooking, `loadByArea`, `loadByActivityType`, and `loadByProject`.
  A group consumes free slots without extra load.
  Other `non_blocking` events leave slots free. Their minutes appear separately in
  `nonBlockingLoadByArea` and `nonBlockingLoadByActivityType`. No `nonBlockingLoadByProject` exists.
  References take no time and leave slots free.
- Timed sleep always stores `blocking`. Check `energyRole` for `"sleep"`.
  Without a role, "sleep" or the word "nap" in the name also qualifies.
  A create or update silently ignores a different `kind`. All-day events never count as sleep.
- All-day calendar events sync as `reference`. A different kind gives `read_only`
  unless the same op unlinks with `calendarId:null`, even on a `readOnly` event.
  This exception excludes `allDaySpan` (§All-day events).

## All-day events

`allDaySpan` describes one event across one or more days.
Other all-day events, such as recurring series, retain the normal series model.

- Read `{startDate, endDate, days, dayIndex}`. `endDate` is inclusive.
  `dayIndex` starts at 1. Each day shows the same bare `id` and that day's `start`/`end`.
  Use `startDate` for the first day.
- Use only the bare id. The server refuses `id@YYYY-MM-DD`.
  Changes affect every day. An `update` with `start` sets the first day.
  Never echo a later day's `start` unless the user wants a move.
- Even without a link, `kind` stays `reference`. Changes give `read_only`.
  An unlinked event permits a kind change if the same op adds `recurrence` or sets timed hours.
  New hours on a linked event give `validation`.
- A `delete` removes an import only from the dial. Relay the `notice` that the calendar keeps it.
  An `update` with `recurrence` on a linked event also gives `notice`.
  Only Reassign repeats the event.
- `clear` keeps multi-day events and returns a `skippedMultiDay` count and `notice`.
  Use `delete` with the bare id to remove one.

## The `integrations` context

`get_schedule` includes `integrations` for accounts with source records, even disconnected ones.
Without sources, it omits the block. Check `status` before you describe sync as active.

- `aiClassify` (bool) controls AI classification and exclusion for imports.
  Provider facts and fixed calendar values still apply when off.
- Optional `aiRules` (string) contains the compiled "AI memory layer".
  It combines account guidance and all calendar instructions into one consistent set of rules for the classifier. It appears only after compilation.
- Optional `aiRuleWarnings` lists up to 20 `{code, field, name}` entries for unresolved
  references to visible categories in `aiRules`. `code` can be `missing_taxonomy_reference`
  or `ambiguous_taxonomy_reference`. `field` can be `area` or `activityType`.
  Explain each unclear or absent category and help the user resolve it.
  Warnings change no rules or categories. Checks cover explicit quotes, labels,
  and `set Area to …` clauses. Silence cannot validate arbitrary prose.
  `includeLookups:false` omits warnings.
- Optional `defaultCalendarId` explains where new dial events publish.
  It requires a user choice, an available writable calendar, a `connected` source,
  and an iPhone for Apple. Reads and writes apply the same conditions.
  A visible default qualifies for writes and series copies
  (§Calendar targets — set them only on request).
  For Inbox defaults and project precedence see inbox.md §Inbox Source.
- Each account in `sources[]` gives `provider`, `status`, `account`, and `calendars[]`.
  Distinguish identical names by `account` (often an email address).
  Only `connected` syncs. Explain absent imports from `disconnected`, `error`, `pending`, or `revoked`.
  For `revoked`, direct the user to reconnect in the app. MCP cannot reconnect.
- Each calendar supplies `id`, `name`, `writable`, import policies, and optional provider `timezone`.
  Use only the top-level `timezone` for spans.
  Writable calendars from calendar sources also show `copyStyle` (§Copy styles).
  Task lists omit it. With `copyStyle:"busy"`, `busyCopyTitle` gives the title.
  `null` means "Busy".
- Check both `writable` and `connected` for `calendarId`. The flag ignores source status.
  Apple also requires an iPhone (§Apple sources).
  A disconnected source gives `read_only`.
- Calendars can remain visible after loss of read access.
  Repeated read failures over 24 hours stop sync and set `writable` to `false`.
  A successful read restarts sync. No separate flag identifies this state.
  Relay the `read_only` message on writes.

## Import policies

Check three policies per calendar for imports.

- `area`: `{mode:"automatic"}` or `{mode:"fixed", areaId}`.
- `activityType`: `{mode:"automatic"}`, `{mode:"fixed", activityTypeId}`, or
  `{mode:"none"}`.
- `kind`: `{mode:"automatic"}` or `{mode:"fixed", kind}`.
- With `automatic`, AI selects the value. A fixed value bypasses AI and wins.

Explain imports from these policies, `aiClassify`, and `aiRules`. Never invent policy fields.
All policies preserve all-day references and timed `blocking` sleep (§Event kinds (the third axis)).
The app can reapply policy changes to existing events in a limited atomic run.
Never simulate this with individual edits or assume it changed all past occurrences.
MCP cannot change policies, calendar AI rules, mirror settings, default copy styles, or busy titles.
Direct the user to the app calendar settings.

## Per-event sync fields

Check events in `get_schedule` and `find_event`.

- `source` gives `"reassign"` for native events or the provider key.
  Look up calendar names in `integrations`.
- `calendarId` identifies the home. Absence means the default and `null` means dial only.
  `mirrorCalendarIds` lists one-way copies. `mirrorStyles` maps copy ids to `full`, `private`, or `busy`.
  Reads omit empty copy lists and style maps. These ids cannot prove delivery.
  Changed occurrences inherit calendar, copies, and styles unless they have their own calendar.
- `homePending:true` means a move to the displayed `calendarId` remains incomplete.
  `source` still gives the current provider.
- `readOnly:true` indicates an unowned calendar or health source.
  Never edit, move, or delete the event. `update` (except `calendarId:null`), `shift`, and `delete` refuse it.
  `clear` skips it. Present it as context. Refer the user to the owner's calendar or health app.
- Exceptions permit `checklist`, a past `reflect` mark, and an `update` that changes only
  `mirrorCalendarIds`, `mirrorStyles`, or both, without `scope:"future"`.
  That update can echo `calendarId`. A new home gives `read_only`.
  For a requested local event, see §Calendar targets — set them only on request.
  Never unlink Health.
- `meeting {url, label}` and `location {text, url?}` appear when the provider supplies them.
- `invitation {answer, peopleCount?}` means another organizer invited the user.
  `answer` gives `none` (no response), `yes`, `maybe`, or `no`.
  Omit this output-only field from writes. MCP cannot answer.
  The user can answer in the calendar or, for Google Calendar and Outlook, in Reassign too.
- `warning` identifies a start that a DST change skips.

## Sync happens automatically on write

No separate tool handles sync. With a connected calendar, `write_events`
sends creates and edits of linked or default calendar events to the provider like dial edits.
`delete_events` also removes linked events at the provider (see §All-day events for exceptions).
Whole series, one occurrence, and `scope:"future"` changes reach the corresponding provider series.

If one imported series occurs twice on one date, the server refuses `seriesId@YYYY-MM-DD`.
Use the changed occurrence `id` from a read.
If a provider deletes a past one-off with a mark or confirmed day review,
Reassign keeps the dial block without its link.

Warn about provider updates only when relevant. Confirm destructive edits first.
Show the `undoToken`.

## Calendar targets — set them only on request

Follow the user's default for creates and edits.
Set targets only when the user names a calendar.
First resolve ids from `integrations` → `sources` → `calendars`.
Calendar ids require a plan with calendar sync (included in the trial).

- On an occurrence id, `calendarId` and `mirrorCalendarIds` fork only that day.
  With `scope:"future"`, they change only the new series.
  `mirrorStyles` on one occurrence gives `validation`. A future split assigns it to the new series.
- A dial-only series or group series owns its copies.
  A different nonempty copy set on one occurrence gives `validation`. "Copies of a repeating
  dial-only activity belong to the whole series. Target the series id." The
  server drops a copy set that equals the current set. On one occurrence of a
  group, it ignores `mirrorCalendarIds: []`. To remove the copies, send
  `mirrorCalendarIds: []` with the bare series id.

### Home and unlink

- Omit `calendarId` on `create` for the default. Use `null` for dial only.
  Dial-only events can have `mirrorCalendarIds`, even on repeats.
  On `update`, supply an id to move or omit it to keep the current home.
- On `update` with a bare id, `calendarId:null` unlinks the whole series.
  It removes the home link and all mirror copies but keeps the block.
  The same transaction first applies any `start`, `end`, `name`, `notes`,
  `areaId`, `activityTypeId`, `projectId`, `priority`, and `kind` edits.
  With this unlink, `mirrorCalendarIds`, `mirrorStyles`, `recurrence`,
  `recurrenceEnd`, `sourceUrl`, or `focusIntervals` give `validation`.
- For an already dial-only event, the server ignores `calendarId:null` and applies other updates normally.
  Use `mirrorCalendarIds:[]` to remove copies.
- Without `calendarId` or copies on a read, the event has no link yet.
  `calendarId:null` stores the dial-only choice to prevent later default publication.
  The raw id of a changed occurrence without a link gives `validation`. Use the bare series id.
- With an occurrence id or `scope:"future"`, `calendarId:null` keeps only the new row local.
  The rest of the series keeps its calendar. A day with its own calendar event gives `validation`.
  Use the bare series id to unlink it.
- Use `calendarId:null` on `readOnly` only for a local event the user requests.
  Never unlink a health event (§Health sources). The owner's event stays unchanged.
  The provider deletes copies. The user can edit the local block.
  It no longer receives the owner's changes.
  The same unlink edits apply. The read-only check skips those fields.

### Copies and errors

- `mirrorCalendarIds` replaces all copies. `[]` clears them.
  Only added ids need checks. Use connected writable calendars outside task lists.
  Existing ids can stay even after disconnection or loss of write access.
  Without a new copy id, new or changed style, or new `calendarId`, the op needs no calendar sync plan.
- Unknown ids give `not_found`. Read-only, disconnected, unreadable, or gone calendars give `read_only`.
  So do Apple calendars without an iPhone to sync them.
  A task list, duplicate id, or home id in copies gives `validation`.
  So does a `mirrorStyles` key outside the copy set.
  A required sync feature absent from the plan gives `permission`.
- Without a live `defaultCalendarId`, a repeat with copies needs a named home
  (§The `integrations` context). Groups are exempt. Omit `calendarId` for groups.
  Without a live default, a `create` with `recurrence` and copies but no `calendarId` gives `validation`.
  An `update` that adds `recurrence` or copies without a home choice gives the same error.
  No link and no earlier `calendarId:null` mean no prior choice.

  "A repeating activity with copies needs a named home. Send calendarId, or send calendarId null to keep the series on the dial only."

  For a real unlink, send `calendarId:null` on the bare id first.
  Send `mirrorCalendarIds` in a second call. A `scope:"future"` update permits both in one op.
- A `scope:"future"` split keeps the copies on the new series, also on a
  dial-only series. The earlier part keeps its copies too. Re-read the range
  after the edit.
- Groups (`isGroup:true`) can block time with copies. See groups.md §Make a group.

## Copy styles

Set `mirrorStyles` only on request to change privacy, restore `full` details,
or restore calendar defaults. Styles affect only copies. The home keeps all details.

| Style | Copy title | Copy notes | At the provider |
|---|---|---|---|
| `full` | the event title | the event notes | a normal event |
| `private` | "Private" | none | a private event |
| `busy` | the copy calendar's saved busy title, or "Busy" when unset | none | a private event with no reminders |

Apple Calendar sync sets no private flag. A `private` copy there still shows
only "Private" and no notes.

On `private` and `busy` copies, `blocking` shows as busy.
`non_blocking` and `reference` show as free. This rule excludes `full` copies.

`integrations` shows `busyCopyTitle` only for a `busy` default `copyStyle`.
A `busy` override on a `full` or `private` calendar still uses its saved title.
MCP hides that title. Never infer "Busy" from an absent field.

- On `create` or `update`, map copy calendar ids to styles in `mirrorStyles`.
  An update replaces the entire map. Read it first and preserve unrelated entries.
  Use the bare series id or `scope:"future"`. Never target a single occurrence.
- Each key must remain in `mirrorCalendarIds` after the op or cause `validation`.
  If the update omits `mirrorCalendarIds`, check the current set.
- Remove one entry or send `{}` for all to restore defaults.
  Groups default to `busy` regardless of calendar. Other copies inherit the calendar's `copyStyle` (default `full`).
  Set `full` explicitly for full details on groups or `busy` or `private` calendars.
- New or changed styles require calendar sync in the plan. Removal does not.

## Mirroring / moving between calendars

- Leave unowned `readOnly` copies alone unless the user requests a local event
  (§Calendar targets — set them only on request).
  Edits to an owned event reach all `mirrorCalendarIds`. Leave those copies alone.
- The app can mirror imports per calendar. Options include off, all events, or AI choice.
  The app previews the rule and can apply it to current events.
  When the rule stops, it removes only its own copies. User copies stay.
  Task lists never serve as mirror sources or targets. MCP cannot show or change this setting.
- Move an owned event between the user's own calendars with `calendarId` on
  `update`, only after you confirm the destination id from `integrations`.

If unsure, read `integrations` first. Explain ownership and provider status. Never guess.
