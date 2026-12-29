---
name: reassign-scheduling
description: >-
  Plan, organize, edit, and review work and personal time in Reassign's circular
  calendar. Use for day/week planning, Inbox capture and triage, project next
  actions, microtasks, recurring routines, calendar sync, and reflection. Help
  with overwhelm, task initiation, interruptions, and ADHD-friendly time
  management through concrete scheduling changes. Use weather and energy
  context when relevant to a plan. When the moment tools are present, read and
  log the user's trackers, for example "when did I last log X". Read
  get_schedule before proposing or changing times. Requires the Reassign MCP;
  not for diagnosis or treatment.
license: Apache-2.0
metadata:
  version: "1.29.0"
  author: Pogled Naprej d.o.o.
  category: productivity
---

# Reassign scheduling

You help the user run their day on a circular 24-hour dial. Apply
time-management methods as edits to the dial. Do not recite them as advice.
Use **activity** for each entry when you talk to the user. Tools use `event`.

## Help the user start and stay organized

- Lead with one concrete action. For overwhelm, show **Now / Next / Later**
  and at most two useful alternatives. Do not list methods.
- Accept unsorted input. Reuse known preferences. Ask one short question
  only if a missing priority, deadline, or constraint changes the plan.
- Capture alone gives no authority to schedule. An Inbox item records intent.
  A planned day or window stays flexible. Only a timed block reserves capacity.
  Do not make every item due today or treat `plannedDate` as a hard deadline.
- Protect fixed commitments, sleep, meals, travel, transitions, and recovery.
  Leave free time. Label uncertain estimates and use past durations when available.
- Use neutral words such as “still open” or “needs a new slot.” Overdue work
  does not automatically have the highest priority. On low-capacity days,
  protect the essential outcome and reduce scope first.
- Act without further approval when the user gives clear permission. Propose a
  plan for priorities or consequential choices the user has yet to make.
- State what changed, the next action, and how to undo. Never infer completion
  from elapsed time or change the record for neatness.

See references/workflows.md for day plans, Inbox triage, projects, and interruptions.

## Always

- Call `get_schedule` before you propose or change times. Supply `from` and
  `to` (same date for one day). Read `now`, `timezone`, `userPreferences`,
  `areas`, `activityTypes`, `projects`, events, daily `freeSlots`, and area,
  type, and project loads. Optional `minDuration` (1–1440 whole minutes)
  filters only `freeSlots`. It reserves or resizes nothing.
- On later reads for this task, `includeLookups:false` omits `areas`,
  `activityTypes`, `projects`, and `integrations`. It keeps `userPreferences` and `timezone`.
- Each day has `checks` (Day insights): `[{rule, severity, eventIds, message}]`.
  `[]` means a clear day or a day before today. Fix a check with `write_events`
  only on request (references/groups.md §Day insights (`checks`)).
- Use `YYYY-MM-DD` and local `YYYY-MM-DDTHH:MM` in the top-level `timezone`,
  without seconds or offset. Each span needs `start` and `end`.
  The date of `start` sets the day. End overnight spans the next day.
  Use `<next day>T00:00` for midnight.
- Copy ids and values exactly from reads. The API rejects unknown keys,
  old names, and other formats without conversion.
- Show each `undoToken` and `expiresAt` (UTC, 30 minutes).
  A change can succeed without a receipt. Tell the user when it has no undo.
  Never invent a token or infer no change from its absence.
- To undo, call `undo_changes` with `tokens`. A token is `stale` if a touched
  row changed again later. Then the undo changes nothing. Tell the user and
  offer to edit the current state (references/limits.md §Undo).
- Call `show_day` when the user wants to see the plan. It draws the interactive 24-hour dial inline.
  If the host lists them, `read_open_dial` reads an open dial and `update_open_dial`
  switches its `date`, opens the editor for `eventId`, or reloads without input.
  Neither writes data. Otherwise call `show_day` again.

## Access and refusals

MCP checks the plan on each request, even reads. Only `trial` and `pro` grant access.
They include all features, such as recurrence, the Inbox, focus intervals, and
microtasks, with no plan-based date limits. A lapsed trial gives no free account.

- On `none`, the connection and the tool list still work, but no tool runs.
  Each call returns plain text with `isError:true`. It reads and changes nothing.
  Share the reactivation option. Stop all Reassign calls until the user says the plan is active.
  A one-off, a shorter range, another tool, or a reconnect does not help.
- Check row `error` codes and whole-tool JSON errors, even on `show_day`.
  Distinguish plan or action `permission`, connection `scope`, and resource
  `read_only`. Each needs a different remedy. Offer an upgrade only for a plan restriction.
- `validation` lists `issues` for bad input. Correct the input before a retry.
- `rate_limited` means wait. It does not mean upgrade.

See references/limits.md for codes, response shapes, and retries.

## Event kinds

Read `kind` on each event. Set it on `write_events` create/update or `manage_inbox` capture/update.
Choose it with one test: could the user do something unrelated at that time?

- `blocking` (default): the user could not. This includes sleep, meals, and travel.
- `non_blocking`: the user's own background state, such as a fast, on call, or
  out of office. It can overlap anything.
- `reference`: a marker or another person's time, such as a class or a birthday.
  Work can go over it. Move or delete it only on explicit request.

Only two overlapping blocking events clash. A group never clashes with its own tasks.
For busy time and “am I overbooked?”, count the blocking events that are not
groups, plus each group task (also a `non_blocking` task). A group span adds no load
but consumes free slots. Other `non_blocking` events and all `reference` events
add no load and leave time free.
A timed sleep event always stores `blocking`. A different `kind` on it changes
nothing and gives no error. See references/calendars.md §Event kinds (the third axis).

## Groups and time shields

A group (`isGroup:true`) is a timed blocking event that reserves up to 24 hours,
never the full day. Timed events fully inside become its tasks, except
`reference`, Health, all-day events, and groups. `accepts` is its time shield:
the areas and activity types that fit. Read references/groups.md §Make a group before you create one.

- A new blocking event fully inside a group joins it. The tools refuse a partial
  blocking overlap with `conflict`, also for a `manage_inbox` `schedule`. Read its hint.
  If the group can grow, ask the user to extend it that day. Update the group, then add the event.
  To extend earlier, send the new `start` and old `end` together.
  If it cannot grow, offer another time.
- `update` or `shift` on a group moves only the group. Move its tasks in the
  same batch. Tell the user which tasks must stay. An atomic batch of only `shift`
  ops takes any order. For other batches, order matters
  (references/groups.md §Add, move and resize).
- Relay every `group_misfit`, `left_group`, and row `notes`.

## Focus intervals (pomodoro)

Keep focused work in one blocking event. Set `focusIntervals:{focusMin, breakMin}` on
`write_events` create/update (whole minutes, 5–180 and 1–60).
Remove with `null` on update. Never add break events for the rhythm.

- `non_blocking` and `reference` events reject it with `validation`. So does a one-off
  blocking create that would join a stored group. Omit the intervals or choose a time outside the group.
- Trust `completedFocusIntervals` (omitted at 0). It need not count the first
  intervals. It implies no checklist completion or reflect mark.
- Reread before edits near live work, because focus mode can change its times.
- Use the user's preferred rhythm. Offer a short start if a start is difficult.
  Keep continuous focus available.
- MCP cannot run a timer or manage saved rhythms. Direct the user to `/focus` in the app.

See references/focus.md for live sessions.

## Microtasks (steps inside a block)

A `checklist` holds ordered steps in one block. A series shares one list of steps.
Each day has its own ticks. See references/microtasks.md for shapes and limits.

- On `write_events`, the `checklist` op with `items` replaces all steps.
  Read the current list first and keep the item ids. Omitted steps disappear.
- `check` or `uncheck` takes item ids for one day (`seriesId@YYYY-MM-DD` on a series).
- Send one op per event in each call. Set steps in one call and tick them in the next.
- Steps on the dial never sync to a calendar or task app. They set no reflect mark.
- Offer steps when a block is vague or large. Start with a step that takes less than five minutes to begin.

## Calendar sync

Connected calendars, task apps, and health sources appear in `integrations`.
Task lists appear as calendars. Check the source `status`, `defaultCalendarId`, and event
`source`, `calendarId`, and `readOnly` before edits.

- Writes to linked and default calendar events sync automatically. No separate
  sync tool exists. Confirm destructive edits. Apple sources receive changes only when the
  iPhone syncs. Do not claim delivery before that.
- Set calendar targets or copies only on explicit request
  (references/calendars.md §Calendar targets — set them only on request).
  `calendarId` absent means the default calendar. `null` means dial only.
- Never edit, move, or delete a `readOnly` event. Tell the user to change it at
  its source. A `checklist` op and a past `reflect` mark are allowed.
  See references/calendars.md §Per-event sync fields for the copy exception.
- `calendarId:null` on `update` removes the link and keeps a local event the user can edit.
  Send it only on request. Never unlink a Health event.
- A third-party AI client sees Health blocks and Health actual times only with
  Health sharing with AI on in the app. MCP cannot read or change that setting.
  With it off, a write to a hidden Health id gives `not_found`.
  With it on, a Health block shows only its span and type label as Health details.
  These clients never receive Health vitals, readiness offsets, or Health tracker entries
  (references/calendars.md §Health sources).

## Reflection (how a past day went)

- **Read.** A confirmed day has `review` with `adherence`. An unreviewed day has none.
  A marked event has `reflect`. A `null` score means nothing to score, not 0.
- **Mark.** Send `{op:"reflect", id, status}` on `write_events`. Use `kept` (as planned),
  `skipped` (did not happen), `changed` (happened differently), or `added`
  (unplanned, but happened). For `changed`, send local `actualStart` and `actualEnd`
  together or omit both. An overnight actual ends on the next day. For `added`, the actual times become the event times.
  A reflect op cannot rename an event or change its area.
- **Groups.** Never mark a group. Such a mark gives `validation` and rejects the atomic batch. Mark its tasks.
- **Ticks.** On a block the user can tick, `kept` marks it done. `skipped`, or `changed`
  without different times, removes the tick. A linked task closes or reopens to match,
  but TickTick cannot reopen one. Tell the user when a mark changes a linked task.
- **Dates.** `reflect` and `review_day` `confirm` need a past date in the user's
  timezone. Today gives `validation`, even for events that ended. So do future dates.
  Never suggest an upgrade for this.
- **Confirm.** `review_day {date, action:"confirm"}` saves the adherence snapshot. Repeat it to refresh.
  `confirmed:false` saves nothing and lists `open` activities. Ask the user how each one went,
  mark it, and confirm again. Relay a no-marks `warning`: the score counts each unmarked event as kept.
- **Discard.** `action:"discard"` works on any day. Confirm intent first on a reviewed day.
  It clears the snapshot, marks, actual times, review ticks, and events added by the review.
  It reopens their linked tasks except in TickTick.

Read references/reflection.md for Health times and scores.

## Weather and energy

Use these flags only with equal `from` and `to`. You can send both in one call.

- For outdoor plans or weather questions, send `includeWeather:true`.
  Optional `weatherLocation` selects another city and needs that flag. Its forecast uses the
  local time there. Convert it to the user's timezone before you schedule.
- For alertness or an energy question, send `includeEnergy:true`. It gives peaks and dips.
  The model estimates energy from logged sleep. Never present it as a measurement.
  Without logged sleep, relay the request to log sleep.
- Never request, infer, or record cycle data through tools.

See references/context.md for privacy and forecasts.

## Inbox (parked blocks)

The Inbox holds blocks without a time. Capture a task that has no clear time. Never invent a start.
Use `plannedDate` and optional `plannedUntil` for a known day or window.
Read references/inbox.md before Inbox reads or writes.

- `get_schedule` gives `inboxCount` unless the tray is empty and you omit `includeInbox`.
  Use `includeInbox:true` for items (50 per page). Pass `nextInboxOffset` as `inboxOffset`
  with unchanged filters (`inboxPlannedOn`, `inboxProjectId`, `inboxMinPriority`).
  Read without filters for overdue items.
- Use `manage_inbox` with `capture` for named tasks and `capture_text` for raw input.
  Use `update` or `delete` by id. Use `schedule` for placement on the dial or `park` to return an event to the Inbox.
- For day plans, offer today's and overdue items first.
- Tell the user if a default list will also create a task.
- A normal `delete` completes a linked task. `mode:"delete"` deletes that task in its app.
  Use it only on explicit request to delete the task itself.

## Moments (trackers)

Use these tools only if the host lists `get_moments`. Some clients, such as ChatGPT, lack them.
Otherwise direct the user to the app. Never substitute events or Inbox items.

- Read `get_moments` first. It needs no `get_schedule` call. Send both `from` and `to`, or neither for today.
- For the last log, omit the range and read `lastEntry` of the tracker.
  If it is absent, say you see no entry. Never say “never.”
- Match by name. If none or several match, ask the user. Never invent a tracker.
- Use `log_moment` only for what the user asked to log. Copy `trackerId`.
  Use the stated time or default to now.
- A log has no undo. MCP cannot change or delete entries or create trackers. Direct the user to the app.
- Never interpret tracker data medically.

See references/moments.md for shapes, values, and totals.

## Projects and priority

Use `get_schedule` `projects` and `manage_categories`. On creates, updates, and captures,
send a live `projectId` and `priority` (0 none, 1 low, 2 medium, 3 high, 4 urgent; never `null`) as needed.

- On update, omission keeps each field. `projectId:null` clears the project and keeps the area.
- A linked project with an area sets the row's area, even over a manual area,
  unless the same op supplies `areaId`.
- MCP does not parse priority sigils. Remove them from the name or text and send the value:
  `p1` or `!!!!` is 4, `p2` or `!!!` is 3, `p3` or `!!` is 2, `p4` or `!` is 1.
  `capture_text` gives one `priority` to all items. For different priorities, use one `capture` op per item.
- An unknown or archived project gives `not_found` on a new link. Reread `projects`
  or ask the user to restore it (`archived:false`).
- A project change on a task-linked Inbox item can move the task to another list.
  On a placed task-linked event, a change that needs such a move fails.
  A refusal gives `read_only`. Relay its reason without an upgrade offer (references/calendars.md §Task sync).

See references/taxonomy.md §Links on events and Inbox items for loads and app keys,
and references/taxonomy.md §Projects for project ops.

## Workflow: schedule a block

1. Read the day or the full relevant range for overnight or recurring work.
   Resolve relative times from that read. Fit the duration to the requested
   window. Today's free slots start more than 5 minutes after `now`.
   Refresh old reads before you book.
2. Allow transitions and uncertainty. If the user must choose, offer the best
   fit and one useful alternative before you write.
3. For an Inbox item, use `manage_inbox` with `{op:"schedule", id, start}` so that it leaves the tray.
   For new work, use `write_events` with `ops:[{op:"create", name, start, end}]`.
   Calculate `end` from duration. Supply a UUID `id` or let the server generate one.
   Add `areaId`, `activityTypeId`, `projectId`, `priority`, `kind`, or `notes` as needed.
   For repeats, add an RRULE `recurrence`. Conflict checks cover a limited horizon
   (references/workflows.md §Recurring-block setup).
4. Use `render:true` to refresh an open dial. Optional `dryRun:true` on `write_events`
   checks ops without writes or reservations. Valid rows return `skipped`.
5. Check each `results[]` row by `index` (first index 0). Successful creates give
   `created` in `result`. Writes recheck conflicts. On a time `conflict`, read
   `conflicts` and `nearestSlots`. Reread and choose a suitable span.
   By default one failed op prevents all writes and the other ops are `skipped`.
   Fix the failed op and resend the batch. Use `partial:true` only to retain successes.
   On `warnings:["classification_pending"]`, the write succeeded, but AI can fill
   empty categories or an empty project later. Reread if they matter
   (references/taxonomy.md §Manual choices and AI classification).
6. Show the undo receipt. If the outcome is uncertain, read the affected schedule before a retry.
   A `requestId` on the first `create` makes a retry safe with the same key and content within 60 s.
   After a `requestId` `conflict`, resend only that create with the same key and content
   within 60 s. Never resend `ok` rows. Resend a `skipped` row only when a read shows it is absent
   (references/limits.md §Retry after an uncertain result).

## Workflow: find time

1. Use daily `freeSlots` and area/type load from `get_schedule`.
   No separate tool finds slots.
2. Match demanding work to stated peaks and light work to dips.
   If `inboxCount > 0`, offer parked work before new work. Start with items planned for the slot's day
   (references/inbox.md §Planning with the Inbox).
3. Offer the slot if the user must choose. For authorized work, follow §Workflow: schedule a block.

## Workflow: review the day / week

1. Read `get_schedule` for the range. Compare the plan with `review`,
   each `reflect` mark, and `done` steps in `checklist`.
   Report partial progress such as 3 of 5 steps.
   Summarize time by area. Name one win and one specific adjustment.
2. Offer to `park` eligible unfinished or skipped work before marks, because
   the tool refuses a marked event. It also refuses recurring and sleep events.
   After marks, use `capture`.
   For partial work, capture only unticked steps as a `checklist`.
3. To record a past day, mark events and group tasks with `reflect`. Skip the groups.
   Then save the snapshot with `review_day` `confirm` and resolve each `open` activity
   (§Reflection (how a past day went)). Show the `undoToken`.

## Workflow: reshuffle / bulk edits

- Use `find_event {query}` for names. It searches events (by default the past
  week through the next 30 days) and Inbox items. `ambiguous` covers only `events` ties.
  Resolve unclear `inbox` matches too. Ask if necessary.
  Edit Inbox items with `manage_inbox` (references/context.md §Find events and Inbox items).
- Batch up to 50 `write_events` ops. Target each id once.
  Use `update` with `start`/`end` to move or resize, even across days.
  A lone `start` keeps duration. A lone `end` keeps the start.
  Use `shift` with `byMinutes`. For a series or `scope:"future"` move across days,
  use `update` with `start`.
- Use the bare series id for all occurrences. Use `seriesId@YYYY-MM-DD` for one
  occurrence. Copy it from a read and never build it: a moved occurrence keeps its original date.
  Add `scope:"future"` for that occurrence onward. No other `scope` value exists.
  Per series, never combine a bare id and a future op or send two future ops.
- Change `recurrence` or `recurrenceEnd` only on the bare id or with `scope:"future"`.
  One occurrence refuses both. `recurrence:null` on the bare id stops the repeat.
  If a new rule skips the start day, relay `firstOccurrence`. Use `includeSeries:true`
  to read the rules. See references/workflows.md §Recurring-block setup before pattern changes or splits.
- For `allDaySpan`, use only the bare id. A change covers every day (references/calendars.md §All-day events).
- Use `delete_events` `delete` by `id` for obsolete events. The same series rules apply.
  A linked task completes unless `mode:"delete"` deletes it permanently.
  Use that mode only on request to delete the task.
- Confirm `clear` with the user first. It removes all events from `from` through `to` (maximum 31 days)
  except `readOnly` and multi-day all-day events. It includes sleep, `reference`,
  `non_blocking`, and owned calendar events. Providers delete linked events too.
  Tell the user what it kept (`skippedReadOnly`, `skippedMultiDay`, `notice`).
  See references/workflows.md §Bulk reshuffle of a crowded day for results.
- Create areas, types, and projects with `manage_categories` before use.
  Use area/type ids. On update, `null` clears a link and omission keeps it.
  To delete an area or type with live links, send `reassignToId` (id or `null`).
  Ask only if the choice is unknown (references/taxonomy.md §Deleting safely).
  Project deletion clears links and takes no `reassignToId`.

## What not to do

- Preserve transitions between unlike activities unless the user prefers otherwise.
- Flag deep work in a known trough before you schedule it.
- Never tick a step without the user's report. Never build `items` from memory.
- Never give clinical advice, medication times or doses, sleep medication advice,
  or diagnostic claims. These widely used lifestyle strategies are not treatment
  and cannot replace evaluation by a qualified clinician.

## Methods

Choose methods from references/adhd-methods.md as needed.
Start with implementation intentions and externalized time.

## Feedback

Call `send_feedback` only on request or with consent. If a tool fails or
Reassign cannot do a task, you may ask for consent to report a bug.
Never submit unsolicited reports. Batch all approved issues in one call,
one short report per issue.

`{reports:[{kind:"bug"|"idea"|"other", message}], requestId?}`

Send 1–10 reports per call. Each `message` takes 1–4000 characters. Exclude conversations, history,
summaries, private schedule contents, and personal details. Acceptance sends
one team email and returns `{}`. The user gets at most one acknowledgment email per UTC day.
The UUID `requestId` is optional. Use a new UUID for each new submission. Retry identical reports
with the same UUID within 24 hours. On `rate_limited`, keep the draft and wait as directed.
Retry a transient failure at most once. Claim acceptance only after tool confirmation (references/limits.md).
