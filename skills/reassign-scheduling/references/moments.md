# Moments (trackers)

A moment records one check-off, count, quantity, or rating in a tracker the user creates in the app.
These tools exclude cycle data. Use them only when the host lists `get_moments`.
Some clients, such as ChatGPT, lack them. Then direct the user to the app to read or log entries.
Never substitute an event or Inbox item.

## Read: `get_moments`

This read-only call needs no prior `get_schedule`.
Send both `from` and `to` (inclusive `YYYY-MM-DD`) or neither for today.
Optional `trackerId` limits the read to one tracker.
The result gives `now`, `timezone`, `trackers`, and `entries`.
Use local `YYYY-MM-DDTHH:MM` in that `timezone`.

- `trackers[]` gives `{id, name, scale, unit?, ratingMin?, ratingMax?, target?, lastEntry?}`.
  `scale` is `tally`, `rating`, or `quantity`. Ratings always have both bounds.
- `lastEntry` gives `{id, time, value, note?, origin}` for the latest visible entry across all dates.
  Absence means no visible entry, not an error.
- `entries[]` gives `{id, trackerId, time, value, note?, origin}` for the range, oldest first.
  An empty list means no visible entries in that range.
- `origin` gives `health` for a health source and `reassign` otherwise. A third-party AI client
  (an OAuth client other than a client-bound Reassign app) never sees `origin:"health"` entries,
  even with Health sharing with AI on. Its `lastEntry` excludes Health.
  Counts can fall below app counts.
- `trackers` lists only trackers available for new entries.
  Entries from archived trackers remain. If an entry's `trackerId` has no match in `trackers`,
  say "an archived tracker". Never guess a name.
- A `trackerId` outside that list gives `not_found`.
  Reread without `trackerId` and retry with a listed id.

### Answer a question

Match by `name`. If none match, say so, list names, and ask the user.
For several matches, ask which one. Never invent or guess a tracker.

- For the last log, omit the range. Give `lastEntry` `time` and, if useful, `value`.
  Compare with `now` for elapsed time. Without `lastEntry`, say you see no entry.
  Never say "never".
- For totals, send the range and known `trackerId`. Count or sum `entries` yourself.
  Compare with `target` only if present.

## Write: `log_moment`

Log one entry only when the user requests it. The call changes nothing else.
Never log an entry because an event ended or a routine is due. Ask first about unclear trackers or values.

- Copy `trackerId` from `get_moments` before each log. Never construct an id or substitute a name.
- Use the user's local `time`. For "At 8 this morning", use the date of `now`.
  Omit `time` if the user gives none. It defaults to now.
- Send the stated `value`. If the user gives none, omit `value` for the tracker default.
  For ratings outside `ratingMin` to `ratingMax`, ask the user. Never adjust the value yourself.
- Optional `note` accepts up to 1000 characters.

Expect `{created:{id, trackerId, time, value, note?, origin}}` with `origin:"reassign"`.
If uncertain, read `get_moments` before a retry to prevent duplicates.
No `undoToken` exists for `undo_changes`. Tell the user to remove incorrect entries in the app.

## Not available through MCP

Direct the user to the app to change or delete entries, create, rename,
or delete trackers, or change targets. MCP cannot do this.

## Guardrail

Tracker data is the user's record, not medical information.
Report only what the data shows. Never interpret values or gaps as symptoms,
health, illness, condition trends, or evidence that treatment works.
Never advise on medication, doses, or times, even for trackers with medicine names.
Apply SKILL.md §What not to do.
