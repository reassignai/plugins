# Reviewing a past day (reflection & adherence)

Adherence shows how closely actual work matched the plan.
Read the plan and marks to discuss a day. To record a day, mark events,
then confirm the day. Day and week reviews and statistics use the saved adherence snapshot.

## Reading: `review` and `reflect` blocks

Use `get_schedule`. Read adherence directly. Never reconstruct it.

- Only confirmed days have `review`. It gives `reviewedAt` and `adherence`
  from the frozen snapshot. Read `event` and `layer` scores (0 to 1),
  `plannedMinutes`, `unplannedMinutes`, and `byArea`/`byActivityType`
  (each `{areaId | activityTypeId, adherence, plannedMinutes}`).
  Both scores return `null` without planned time. Without planned time in an area,
  `layer` also returns `null`. This means "nothing to score". Never substitute 0.
- Marked events in `get_schedule` and `find_event` carry `reflect` with `status`.
  Only `changed` with recorded times includes `actualStart`/`actualEnd`.
  For `added`, read `start`/`end` instead. Untouched events omit `reflect`.
  See §Health actual times before you infer that a mark is absent.
- Report `checklist` steps (`{items:[{id,text,done}]}`) and marks independently.
  Steps show partial progress for this occurrence. A `kept` event can have zero ticks.
  A fully ticked list can lack a mark. Never infer either from the other or add a mark from a count.
- `completedAt` records a done tick (`null` without one). A tick answers `confirm` independently of `reflect`.
- `show_day` adds one line about adherence for a reviewed day.

## Marking: the `reflect` op on `write_events`

Use the normal atomic batch and undo rules for `create`/`update`/`shift` (limits.md).
A mark reserves no time and causes no time conflict.
Read prior marks first. Use a past occurrence in the user's timezone.
Today and future days give `validation`, even after today's event ends.
Wait until tomorrow to mark today through MCP.

`{op:"reflect", id, status, actualStart?, actualEnd?}`

| `status` | Meaning | Actual times | Effect on a block the user can tick |
|---|---|---|---|
| `kept` | As planned | Omit both (else `validation`) | Set the tick |
| `skipped` | Did not happen | Omit both (else `validation`) | Remove the tick |
| `changed` | Happened differently | Send both or neither | Different times preserve the tick. Otherwise remove it. |
| `added` | Unplanned work that happened | Both become the event time | Keep the tick unchanged |

Use local `YYYY-MM-DDTHH:MM`. End overnight work on the next day.
For `changed`, `actualStart` can fall on the event day or one day earlier.
Earlier dates give `validation`. Times equal to the plan store a bare `changed`.
Omit both if exact times are unknown. For `added`, `actualStart` must fall on the event day.
An `added` row permits all edits.

- A planned event permits only status, actual time, and done tick changes through `reflect`.
  The server rejects a rename. Name, area, activity type, kind, and recurrence stay fixed.
  Use a normal `update` for a separate metadata correction.
- Copy `seriesId@YYYY-MM-DD` from a read to mark only that occurrence.
  Never mark the base series.
- Skip each group (`isGroup:true`). A group mark rejects the atomic batch with `validation`
  "A group takes no review mark: review the activities in it."
  Mark its tasks instead.
- For up to 30 minutes after the end, focus mode offers "As planned".
  It records `kept` on that occurrence only. Check before you ask again.
  Interval ticks never set a status (focus.md).

### Linked tasks

For Todoist, Google Tasks, Microsoft To Do, Linear, TickTick, and Apple Reminders,
the same atomic batch and undo receipt cover task completion.
`kept` closes the task. `skipped` or a `changed` mark that removes the tick reopens it.
`changed` with different times and `added` leave it alone.
Tell the user when a mark changes a linked task. No separate call applies.

TickTick cannot reopen tasks. Apple Reminders gets the change at iPhone sync.
Do not claim completion there yet (calendars.md §Providers).

### Health actual times

A health source can write actual times to a planned block that matches
a sleep, workout, or mindful record (calendars.md §Health sources).
`reflect {status:"changed", actualStart, actualEnd}` does not identify the author.
Never attribute these times to the user on that basis.

- A third-party AI client sees these times only with Health sharing with AI on in the app.
  MCP cannot read or change that setting. With it off, `get_schedule` and `find_event`
  omit `reflect` if only Health supplied times. Other results omit `actualStart` and `actualEnd`.
  A block without `reflect` can have a mark. Do not call it unreviewed.
- User marks and manual edits win. Health skips confirmed days and series that a calendar owns.
  Otherwise a series write forks the occurrence.
- These times count as a mark and answer `confirm`. They prevent the "no marks" warning.
  `park` refuses the event even before your review.
- Health can write today. On past days, `kept` or `skipped` replaces these times.
  `review_day` `discard` clears them with all other marks for the day.

## Confirming / discarding the day: `review_day`

`review_day {date, action:"confirm" | "discard"}`

Both actions use the scoped write path. Show each returned `undoToken`
for `undo_changes` within 30 minutes (limits.md).

**Confirm.** `action:"confirm"` freezes the day's adherence on the review row.
Repeat to refresh the snapshot. Confirmation is idempotent.

A timed block that the user can tick needs a done tick, a mark, or actual times.
Exclude groups, `reference`, sleep, read-only records, and calendar imports.
These never stop confirmation. `taskDone:true` counts as a tick.
An overnight block still in progress is not open.

If any block needs an answer, expect `confirmed:false` and `open` (`id`, `name`, `start`, `end`).
The tool saves nothing and returns no error or `undoToken`.
Ask how each open block went. Never guess. Send `reflect` ops and confirm again.

With no marks and no open blocks, confirmation succeeds with a `warning`.
The score counts each unmarked event as kept. The warning ignores groups.
Relay it or mark events first.

**Discard.** To restart or remove an accidental review, use `action:"discard"`.
Confirm intent first for a reviewed day. This destructive action deletes the review row,
clears `kept`/`skipped`/`changed` marks and actual times, and removes review-only `added` events.
It clears old group marks but keeps groups.
It removes ticks that the review set in the app or through `reflect`,
and reopens their linked tasks except in TickTick. Ticks from outside the review stay.

## Past-day review

`confirm` requires a past date. No upgrade changes this `validation` rule.
`discard` works on any day, even for today's check-offs.
Without a review, marks, or review ticks, expect success with `noop:true`,
`updated: []`, `deletedIds: []`, and no `undoToken`.
Active trials and subscriptions have no historical edit limit (limits.md).

## Putting it together — record a day

1. Read the past day with `get_schedule`. Check prior marks, any `review`, and checklist progress before you ask.
2. First tick any steps the user reports as complete. Use `checklist` `check`
   by item id for that occurrence in a separate call.
   Offer to park eligible work now. A mark or Health actual times prevent `park`.
3. Batch the reported `reflect` ops, one per event id.
   Confirm the day. Resolve any `open` blocks as above.
4. Show undo and summarize the saved `review` by area and type.
   Name one win and one specific adjustment. Apply it when possible (workflows.md §Weekly review).
5. For skipped or partial work, `capture` unticked steps as a new parked `checklist` (inbox.md).
   Use `capture` here, because `park` refuses a marked event.
   Never change the past template to tidy the record.
