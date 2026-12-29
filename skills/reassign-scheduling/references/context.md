# Search, weather, and energy

## Find events and Inbox items

Use `find_event {query}` for a name without an id.
It returns `events`, `inbox`, `inboxMatchedCount`, `nextInboxOffset`, `ambiguous`, and `timezone`.
Both searches ignore case and accents.

- **Events.** Fuzzy matches appear best first. The default window covers the past week
  through the next 30 days. Override with `from`/`to`.
  More than 92 days or `to` before `from` gives `validation`.
  Any actual overlap with the inclusive range counts, even from a prior night.
  An end at midnight at the start of the first day does not count.
  `timeOfDay` tests the actual start only.
- **Scores.** Each event has an output-only name `score` from 0 to 1
  (1 exact, 0.9 prefix, 0.75 substring). Results exclude scores below 0.34.
  Never infer intent from similarity. Omit `score` from writes.
  Each series returns its best match, even a renamed occurrence.
  The nearest to today wins a tie. Copy that id to edit that occurrence.
- **Inbox.** Names must contain the query. Results follow tray order,
  up to 50 per page, with `get_schedule` `inbox` fields and no `score`.
  `inboxMatchedCount` counts all matches. Pass non-null `nextInboxOffset` as `inboxOffset`
  with unchanged query and filters until you cover the requested scope.
  Events repeat on each page. Restart pagination after an Inbox write.
- **Filters.** `areaId` and `activityTypeId` apply to both collections.
  `from`, `to`, and `timeOfDay` apply only to events.
  Inbox matches can have any planned date or none. Check dates yourself
  or use `get_schedule` with `includeInbox:true` and `inboxPlannedOn` for one day.
- **Target.** `ambiguous:true` indicates a tie between distinct events.
  Two occurrences of one series never qualify. Check multiple plausible Inbox
  items and event/Inbox collisions separately. Ask if intent remains unclear.
- **Write.** Use `write_events` to edit events and `delete_events` to remove them.
  Use `manage_inbox` to edit, remove, or place Inbox items.
  `{op:"schedule", id, start}` needs the item id to remove that intention from the tray.

## Read weather and energy for one day

Use `get_schedule` with the same ISO date for `from` and `to`.
Request `includeWeather:true`, `includeEnergy:true`, or both.
Either true flag on multiple days gives `validation`.
For a week, read the schedule first. Request individual reports only where they affect placement.
`includeLookups:false` shortens later reads.

`weather` and `energy` contain text. Events and free slots keep structured spans in the top-level `timezone`.

### Weather

Without weather options, a saved city or one from the timezone permits a one-line headline.
It covers the requested day or today within a multi-day range.
Other ranges omit it. `show_day` also gives a headline.

- Use `includeWeather:true` for outdoor or weather-sensitive plans and explicit weather questions.
  The full forecast replaces the headline. It gives the temperature range, conditions,
  rain window, daylight, and details by part of day.
- Default to the user's city. Another place needs `weatherLocation` and `includeWeather:true`.
  `get_schedule {from:"2026-10-03", to:"2026-10-03", includeWeather:true, weatherLocation:"London"}`
  reads October 3 in London.
- An override gives dates and times in the forecast's stated local timezone.
  Convert windows to the user's schedule timezone before writes. Account for midnight date changes.
- Relay absent locations or unavailable forecasts. Never invent conditions.
  Describe a city from the timezone as an estimate.
- Choose dry daylight for outdoor work. Offer to move blocks if the forecast predicts rain.
  Combine daylight with energy peaks if useful (adhd-methods.md §Chronotype / energy placement).
  Act only on stated weather or mood preferences.

### Energy

Use `includeEnergy:true` when alertness affects placement or the user asks about energy.
The forecast gives peaks, dips, today's current level and causes, and calibration state.
It uses sleep logs, tracked caffeine and other intakes, and energy logs.

- The requested day uses habitual sleep for future dates or available sleep records for past dates.
  The model estimates energy. Never report the estimate as a measurement or a record of how the user felt.
  Without at least one night of sleep data, relay the request to log sleep. Never invent a curve.
- Respect stated energy and capacity. Place hard work at peaks and admin or errands in dips.
  Offer to move hard work out of dips. Never move it silently.
- The dial layer defaults to off. `show_day` shows energy only if the user enables it.
  The flag reads the report independently and leaves the layer unchanged.
- Output-only `energyRole` of `"sleep"` identifies sleep. Without a role,
  the model can use the name or hours.
- Connected health sources can affect forecasts. A Health night on the dial counts as sleep.
  HRV and resting heart rate can supply a readiness offset.
  The report names no vital or readiness driver. Never infer a vital.
- Third-party AI clients (calendars.md §Health sources) receive no Health vitals,
  readiness offset, or Health moment entries. Health blocks and Health actual sleep times
  on the user's own blocks count only when the user turns on Health sharing with AI in the app.
  The app curve can differ by design.
- The app energy layer can include a menstrual-cycle rhythm. AI surfaces and MCP reports exclude cycle data,
  so a difference from the app curve can be intentional.
  Never ask for, infer, or record cycle data through a tool.
- ChatGPT receives no tracker entries. Its report excludes intake and energy level logs.
