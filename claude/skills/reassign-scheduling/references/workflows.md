# Extended workflows

Start with `get_schedule`. Read `now`, areas, activity types, projects,
`userPreferences`, and load. Respect existing authority. Use `write_events`
for edits, `delete_events` for removals, and `manage_inbox` for parked work.
Each accepts up to 50 ops, atomic unless `partial:true`. Show each returned `undoToken`.

## A manageable day plan

1. Read today and, if relevant, the Inbox. Read all pages for a complete review.
   Share tool data only when it helps a decision.
2. Protect fixed commitments and essential personal time. Use known priorities.
   If unclear, ask one question: “What would make today feel handled?”
   Do not require a rank for every item.
3. Choose one essential outcome and a few options that fit.
   Verify consequences before you promote overdue work. A planned date sets no deadline.
   Leave blocked work untimed and name what it needs.
4. Show **Now / Next / Later** with a first action, the next commitment,
   and what can stay in the Inbox. Explain consequential choices.
   Without prior authority, get the user's choice before you move commitments or place work.
5. Reserve only what fits with transitions and room for interruptions.
   End with the next start or action and undo tokens. Offer the dial if it helps.

## Inbox triage and project organization

1. Accept unsorted input as it comes. Never require categories or invent dates.
   Keep the user's words unless they request organization or clarification.
2. Read items before you merge or replace them. Present small groups.
   Read all pages for a large Inbox. Never claim complete review while `nextInboxOffset` points to unread items.
3. Separate actions, later ideas, and work that depends on others or external conditions.
   MCP has no dependency or status tool. Record dependencies or reasons to wait in notes.
   A planned follow-up date gives no automatic reminder.
4. Record the project outcome and next available action. Reuse areas, types,
   and projects by meaning. Link steps with `projectId`. Use one `checklist`
   per session and separate blocks only for distinct times.
   Never book the project and all its steps again as blocks that compete.
5. Offer to keep, clarify, plan, or remove items as needed.
   Age alone warrants no removal. Stop at the requested scope.

See taxonomy.md §Links on events and Inbox items and inbox.md for filters.

## Restart after an interruption or an overrun

1. Reread today. Live focus can change the end. State the time and next fixed commitment without blame.
2. Keep reported progress. Elapsed time alone never warrants `skipped` or a day reset.
3. Offer one small restart and, if necessary, one alternative.
   Protect the next commitment. Reduce scope or park work. Do not push every later event into the evening.
   Confirm a tradeoff that the user did not already authorize.
4. Keep the next action and completion history. Park eligible unreviewed one-offs.
   Capture only unfinished parts of partial or reviewed work. Avoid duplicates on retries.
5. Apply the choice, show undo, and end with a usable next action.
   A usable next step suffices even if other items have no new dates.

## Weekly review

1. Set `from` and `to` to cover the past week. Summarize the data.
2. Report planned time by area from area/type load, project totals from `loadByProject`,
   and actuals from reflection. A plan alone proves no completion.
   Use `done` steps for partial progress. Name one win and one specific adjustment.
   Repeated partial work suggests a plan change. Avoid blame.
   Consider interruptions, scope, and dependencies before you suggest a shorter step or different duration.
3. Apply the adjustment now within your authority. Move deep work out of a trough
   with `write_events` `update` and `start`, or protect a recurring Q2 block
   (adhd-methods.md §Eisenhower / Q2 protection).
4. If the user wants a routine and none exists, schedule next week's review.
   `recurrence:"FREQ=WEEKLY"` repeats on the weekday of `start`.

## Multi-day project chunking

1. Read `freeSlots` across the project dates.
2. Make each action a concrete event. Choose a first step that starts in under five minutes
   (adhd-methods.md §Chunking).
3. Place work in daily peaks with one atomic `write_events` batch of `create` ops.
   Fix rejected ops and resend. Park excess work with a planned day or window.
4. Preserve explicit constraints. Label estimates and allow transitions and uncertainty
   (adhd-methods.md §Transition buffers).
5. Call `show_day` for the first project day and show the `undoToken`.

## Recurring-block setup

1. Check availability across the intended pattern. To read masters, use `get_schedule` with `includeSeries:true`.
   Each `series` row gives the rule, anchor span,
   `nextOccurrence`, override counts, `kind`, `source`, `areaId`, `activityTypeId`,
   `calendarId`, `mirrorCalendarIds`, `mirrorStyles`, and `readOnly`.
   Read `notes` from events. A `series` row omits them.
2. Use `write_events` `create` with `recurrence`. No presets exist.
   Send one RRULE line of at most 500 characters. Use `FREQ` of `DAILY`,
   `WEEKLY`, `MONTHLY`, or `YEARLY`. Omit `DTSTART` and `TZID`.
   Unknown parts, invalid values, no occurrence, or two occurrences on one day give `validation`.
   Set inclusive `recurrenceEnd` (`YYYY-MM-DD`) or omit it for no end.
   If the rule skips the start day, read `firstOccurrence`.
   Conflict checks cover 90 days from the start day.
3. Explain the scope before a move or update. Copy the occurrence id
   `seriesId@YYYY-MM-DD` for one day. Add `scope:"future"` for that occurrence
   and all later ones. No other `scope` value exists. Use the bare id for the whole series.
   Target each id once, with at most one future op per series.
   Never combine that op with its bare id.
4. Tell the user before a pattern change. Change `recurrence` or `recurrenceEnd`
   only on the whole series or with `scope:"future"`. A single occurrence refuses both.
   Use `update` with `recurrence:null` on the bare id to stop repeats.
   A single occurrence or future split refuses `sourceUrl` unless it equals the current value.
   For calendar fields, see calendars.md §Calendar targets — set them only on request.

| Pattern | RRULE |
|---|---|
| Weekdays | `FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR` |
| Selected weekdays | `FREQ=WEEKLY;BYDAY=MO,WE,FR` |
| Every two weeks | `FREQ=WEEKLY;INTERVAL=2` |
| Nth weekday of a month (here, the second Tuesday) | `FREQ=MONTHLY;BYDAY=2TU` |

A new pattern on the bare id without a new day can move the start to the first match.
The result then includes `firstOccurrence` and `notice`.
The update removes changed days from today onward that the new rule skips,
except days with live focus. A new end date alone moves or removes nothing.
These rules also cover `scope:"future"` on the first occurrence.

Each occurrence returns output-only `seriesId` and `originalDate`. These match the two parts of its id.
A moved occurrence keeps its original id. Use `start`/`end` for the actual span.
`nextOccurrence` uses the actual day.

Overrides keep the series `recurrence`. Unless they have their own calendar,
they inherit the calendar, `source`, and copy fields. Overrides of a `readOnly` series also show `readOnly:true`.

A future split also edits the changed occurrence at the boundary.
A new `start` or `end` replaces its time with the new series time.
Other edits keep its time and apply the sent fields. The result echoes that occurrence.
Later moved overrides retain their fields. Reread the range before another edit.

## Bulk reshuffle of a crowded day

1. Check the day's energy and load for misplaced work.
2. Use one atomic `write_events` batch. Use `update` for time, name, area, or type.
   Use `shift` with `byMinutes` for offsets. Move group tasks too
   (groups.md §Add, move and resize). An atomic batch of shifts alone frees all
   target slots first, so two events can swap.
3. Restore lost buffers.
4. Use `delete_events` `delete` by id for obsolete work.
   On an occurrence id, `scope:"future"` returns the shortened series in `updated`.
   Use `clear` only to empty a range. Confirm with the user first.
5. Call `show_day` and show the `undoToken`.

For `clear`, send `from` and `to` (equal for one day, at most 31 days).
A `to` before `from` gives `validation`. The call removes all events except
`readOnly` and multi-day all-day events. It removes sleep, `reference`,
`non_blocking`, and owned linked events, also at the provider.
Read `breakdown` (`oneOff`, `recurringOccurrence`, `override`), up to 50
`items` (`date`, `name`), and `truncated`. Read `skippedReadOnly` when such events remain.
For multi-day exceptions, read `skippedMultiDay` and `notice`.
Use `delete` on the bare id to remove one.

## Find and edit an event or Inbox item without an id

Follow context.md §Find events and Inbox items for `find_event`,
filters, pagination, ties, and the correct write tool.
`ambiguous:true` covers event ties only. Ask if several Inbox items, or an event and an Inbox item, can match.
Place an Inbox item with its `schedule` op, so that it leaves the tray.

## Working a connected calendar (sync)

1. Check `integrations`, each source `status`, `defaultCalendarId`, and event ownership before edits.
2. Writes to linked or default calendar events sync automatically. Show the `undoToken`.
3. Never edit, move, or delete a `readOnly` event. Use it as context.
   Refer the user to the owner's calendar or health app.
   See calendars.md §Per-event sync fields for the exceptions.
4. Explain an import's classification from calendars.md §Import policies.
   A `fixed` mode sets the value. With `automatic`, the AI chose it.
   Refer the user to the app calendar settings to change a policy.
5. Set `calendarId`, `mirrorCalendarIds`, or `mirrorStyles` only on explicit request.

## Working the Inbox (parked blocks)

Use inbox.md §Planning with the Inbox for capture, placement, overdue work,
and recovery. See groups.md §Add, move and resize for a group conflict.
Capture work that has no clear time or does not fit. Never force it onto the dial.
Propose placements and `schedule` them on approval.
Offer to `park` skipped or unfinished work before you mark it. If the tool refuses,
edit on the dial. Use `capture` for unticked steps in a new block.

## Breaking a block into microtasks

Follow microtasks.md §Planning with microtasks. Propose steps first unless
the user already gave approval. State the series or occurrence you used.
Show the `undoToken`. See inbox.md for parked checklists.

## Reference & non-blocking events

Use `write_events` `create` with `kind` per calendars.md §Event kinds (the third axis).
Use `reference` for another person's event and `non_blocking` for the user's own background state.
Work can go over both. Neither is a clash.
Respect the intent of each band. For example, keep meals outside a fast.
