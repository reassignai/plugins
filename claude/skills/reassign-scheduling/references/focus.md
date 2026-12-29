# Focus intervals and live focus

Use one `blocking` event for focused work. The user selects or drags the whole pomodoro block.
It repeats and syncs as one event. The cadence determines scheduled breaks.
Live pauses add break spans to the same event. Never create separate break events.

## Set a rhythm

Use `focusIntervals:{focusMin, breakMin}` on `write_events` `create` or `update`.
Use whole minutes, `focusMin` 5–180 and `breakMin` 1–60.
Examples include `{focusMin:25, breakMin:5}` and `{focusMin:50, breakMin:10}`.
Breaks separate intervals. The block ends with focus.
The cadence excludes banked pauses. Never list individual intervals.

Only `update` accepts `focusIntervals:null` to remove a rhythm.
Series forks and splits retain it. `non_blocking` and `reference` give `validation`.
For a one-off create inside a stored group, see groups.md §Add, move and resize.

## Read the session

- Reads show `focusIntervals` for a rhythm and `completedFocusIntervals` only above 0.
  A block without either omits both fields. Users mark individual intervals.
  A count of 2 out of 4 need not mean the first two.
  No field counts planned intervals. A pause can extend `end` without another interval.
  Trust the count. Never derive it from `start`/`end`.
- Only a live session has `focusState`. `running_scheduled` and `paused_scheduled`
  indicate a planned block (the `_scheduled` suffix). `running` and `paused` indicate an ad hoc session
  that grows with the clock.
- `focusBreaks` lists banked spans with `start`/`end` rounded down to the minute.
  Reads omit it without breaks. During a pause, the last span stays open.
  Its `end` gives the stop the session can reach.
- Interval ticks never set `reflect` `status` or imply checklist completion.
  A reflect mark never fills intervals. Never infer one from another.
  Trust returned reflect and checklist fields. For up to 30 minutes after the end,
  "As planned" can record `kept` without a review (reflection.md).

## Use focus mode

Direct the user to `/focus`. The dial moves under a fixed time marker.
The page names the current block and lets the user tick intervals.
Any blocking event works. Without a rhythm, it has one focus segment.
The user can pause or resume live focus and save custom rhythms to the account. MCP sets explicit event intervals only.
It cannot manage presets, run a timer, or start, pause, or finish a session.
Do not narrate a timer. See adhd-methods.md §Pomodoro.

A start, pause, resume, or finish can change times and recorded actuals
or create a series exception for that day. Banked pauses or a limited
live reservation can affect the saved end. Reread before you plan around active work.
Never infer session state from `focusIntervals` alone.
Use the app controls for sessions and planned time changes. Never guess MCP edits.
