# Areas, activity types, and projects

An area identifies a part of life. An activity type identifies a mode of work.
Independently, `kind` determines time use (calendars.md §Event kinds (the third axis)).

- One area's `color` fills the event arc. Use a lowercase hex value `#rrggbb` or get `validation`.
- An activity type adds a `pattern` over the color. Use `solid`, `hatch_r`,
  `hatch_l`, `cross`, `horizontal`, `vertical`, `grid`, `dots`, `waves`, or `chevron`.
- Each name accepts up to 60 characters.

## Creating them with `manage_categories`

Send `areas`, `activityTypes`, `projects`, or `projectSections` together or separately,
up to 50 ops per array. Use these area ops. For types, substitute `pattern` for `color`.

- `{op:"create", name, color?}`. Omit `color` for automatic choice.
- `{op:"update", id, name?, color?, order?}`
- `{op:"delete", id, reassignToId?: id | null}`

The batch defaults to atomic. Use `partial:true` to keep successes.
A call without ops gives `validation` "Provide at least one area, activity-type, project or project section op."
Each result array uses its own input indexes. Expect `areas` and `activityTypes`.
Expect `projects` and `projectSections` only for arrays with ops.

A create or update returns `created` or `updated` with `{id, name, color | pattern}`.
A delete lists `deletedIds`, input id first. For a shared default with a user copy,
either delete lists both. With a target id, `movedEvents` counts events that moved.

A create or rename that duplicates a name within one kind gives `conflict`.
The check ignores case, accents, and extra spaces. Reuse the id in the message
or choose another name. Projects differ (§Projects).

Read `areas` and `activityTypes` from `get_schedule`. Create absent categories
with `manage_categories` first. Use returned ids in `write_events` with
`areaId` and `activityTypeId`. Names cannot replace ids.

## Manual choices and AI classification

Native creates protect `kind` (even default `blocking`) and explicit non-null
`areaId` and `activityTypeId`. For either category on create, `null` and omission both permit later AI classification.
For a native event without a calendar, the AI must choose an area and type for unset fields.
A create without an area usually gets one. Inbox items allow "none".

AI can fill an empty `projectId` on native events or Inbox items.
The area then follows the project. AI respects project clears and never replaces a project.
A manual area limits the choice to projects of that area. AI assigns no project to imports or task app items.

On native updates, explicit choices remain manual even if they repeat an AI value.
Use `areaId:null` or `activityTypeId:null` after creation to preserve an empty field,
even if already empty. Inbox updates also respect clears.
Omission keeps ownership. Successful undo restores prior ownership.

`classification_pending` signals a queue for eligible fields only.
Reread if categories matter. Never fill deliberate gaps for appearance.

## Editing globals forks them

An edit to a shared area or type creates a personal copy.
Read the effective id and `forkedFrom` from the result. The id can change.
The copy takes the user's event, Inbox, tracker, and group `accepts` links,
plus project links for areas. Old global ids in `areaId`, `activityTypeId`,
or `accepts` resolve to the copy for `write_events`, `manage_inbox`, and `reassignToId`.

## Deleting safely

You can delete personal entries and shared defaults.
Deletion of a default or personal copy hides the default for this user only.
`get_schedule` omits hidden entries from `areas` and `activityTypes`.
Event writes that name them give `not_found`.

Live events, Inbox items, active trackers, calendar defaults, and live projects
(for areas) require `reassignToId` on delete. Otherwise `validation` gives
`usage` (`{events, inboxItems, trackers, calendars, projects?}`) and `reassignTargets` (`[{id, name}]`).
Counts cover both default and copy ids. They exclude deleted events and archived trackers or projects.

Show counts and ask for any missing choice. Send known choices on the first delete.
`reassignToId:"<id>"` moves links, even area links on projects.
`reassignToId:null` clears them. Without live links, you can omit `reassignToId`.
A group `accepts` id never blocks deletion. A shield that loses its last id becomes `{}` and accepts any task
(groups.md §Taxonomy effects).

Show the returned `undoToken`. It reverses the call within 30 minutes (limits.md).
Undo restores the entry or hidden default, links, and shields.
A later change to an affected group makes undo `stale`.

## Projects

A project names a goal with an optional area. It has no shared default, fork, or `reassignToId`.
The dial uses the area color. App lists can use the project `icon` and `color`.
`projects` ops follow area and type ops in the same transaction.

- `{op:"create", name (1-60), areaId?, id?}`. A new project has no default list.
- `{op:"update", id, name?, areaId? (null = no area), publishCalendarId? (null
  = off), icon?, color?, order?, archived?}`. The input schema lists the `icon`
  names. `color` is lowercase `#rrggbb`. `icon: null` gives the default "#",
  and `color: null` gives the area color. An update with no field fails with
  `validation` "Provide a new name, areaId, order, archived, publishCalendarId,
  icon and/or color to update."
- `{op:"delete", id}`.
- `{op:"split", id, linkId}` and `{op:"relink", id, linkId, archiveEmpty?}`
  (below).

Only calls with project ops return the `projects` row array.

| Op | Row |
|---|---|
| create | `created {id, name, areaId, publishCalendarId, icon, color}` |
| update | `updated {id, name, areaId, archived, publishCalendarId, icon, color}` |
| delete | `{deletedIds}` |
| split | `split {id, name, areaId, fromId, linkId, movedItems}` |
| relink | `relinked {id, fromId, linkId, movedItems, noop?, archivedFrom?}` |

`noop:true` on a relink means no change and no undo receipt.

**Name.** The user's live project names must be unique, even across areas.
The check ignores case and extra spaces but respects accents.
A duplicate gives `conflict` `"A project named <Name> exists in <Area>."`.
Without an area, expect `No area`. A concurrent write gives `"A project named <Name> exists."`.
Find the id in `get_schedule` `projects`. Archived names remain available.
Restoration can cause the same `conflict`.

**Archive.** `archived:true` keeps links and lookup visibility but blocks new links.
`archived:false` restores the project.

**Delete.** Deletion clears event and Inbox project links, keeps areas, and removes sections.
A synced task list that feeds the project causes `conflict` "Link the task list to a different project first."
A Linear feed gives `conflict` "Link the Linear project to a different project first, or archive this project."
Offer an archive instead.

**Default list.** `publishCalendarId` selects the list for new project Inbox items without a list.
Use a live writable task list that feeds the project and accepts new items.
Otherwise expect `not_found` "Task list not found, not writable, or not a list of this project."
A malformed id gives `not_found` "Task list not found or not writable."

**Split and relink.** Use `linkId` for one task list or Linear project.
`split` moves it from `id` to a new project "{list name} ({Provider})" in the same area.
A duplicate name gets " 2". Later syncs preserve the move. A wrong `linkId` gives
`not_found` "Task list or Linear project not found, or it does not feed this project."
`relink` directs the feed to live project `id`. Use a task list or Linear project that belongs to the user.
An unknown or unowned `linkId`, a calendar, or a Linear team gives `not_found`.

Both ops move Inbox items and dial events. `movedItems` counts only Inbox items.
No task moves in the provider app. Items lose their sections.
The old project loses its default list if that list moves.
For relink, `archiveEmpty:true` archives an empty former project and returns `archivedFrom:true`.
A section counts as content.

**Visibility.** MCP reads hide feed links. `projects` omits `publishCalendarId`.
Only create and update rows show the default list.
`integrations` → `sources` → `calendars` gives task list ids without `projectId`.
No MCP read lists Linear project ids.
Use `split`, `relink`, and `publishCalendarId` only for lists or projects the user names.
For a Linear relink without a known id, direct the user to the app.

**Undo.** The call's `undoToken` reverses project ops, restores links and sections,
and reverses splits and relinks. A create or split counts in `removed`, other ops in `restored`.
Undo gives `stale` in these cases.

- An event, Inbox item, section, calendar, or Linear project now links to a project the call created.
- A split or relink now feeds another project, or the former project disappeared or entered the archive.
  Undo restores a project that `archiveEmpty` archived unless a live project took its name.
- Another live project holds the name to restore.

A new name on the relink target does not cause `stale`. A lost parent area restores as no area.

### Project sections

Only Inbox items have sections. A section stays in one project.
Section ops follow project ops. A project holds at most 100 sections.

- `{op:"create", projectId, name (1-60), order?, id?}` puts a new section last.
  An archived project gives `validation`.
- `{op:"update", id, name?, order?}` without either field gives
  `validation` "Provide a new name and/or order to update."
- `{op:"delete", id}` leaves items in the project without a section.

Expect `created` or `updated` with `{id, projectId, name, order}`, or `{deletedIds, movedItems}`.
No read lists sections, even `get_schedule` `projects`.
Only section writes and Inbox items show section ids.
Read all `inboxProjectId` pages for `projectSectionId` and `projectSectionName` before creation.
Empty sections remain invisible, so names can repeat. `manage_inbox` returns only `projectSectionId`.

The same `undoToken` reverses section ops.
Undo gives `stale` if an Inbox item now uses a new section or a deleted section lost its project.

### Links on events and Inbox items

`get_schedule` lists `projects` as `[{id, name, areaId, archived?:true}]`.
A null `areaId` means no area. Daily `events`, `find_event` hits, write echoes,
and Inbox items carry `projectId` (null if absent) and `priority`.
A `series` row has neither. Inbox items also carry `projectSectionId`.

`loadByProject` gives busy time as `[{projectId, minutes, eventCount}]`, most minutes first.
`projectId:null` groups work without a project.
Reads of 2 or more days add top-level totals. A cross-midnight event counts once
in `eventCount` with minutes from each day.

The Inbox editor offers priority. The event editor lacks it.
Use digit keys on a selected event or a final sigil on a create line.

| App key | Sigil | `priority` |
|---|---|---|
| 1 (`p1`) | `!!!!` | 4 urgent |
| 2 (`p2`) | `!!!` | 3 high |
| 3 (`p3`) | `!!` | 2 medium |
| 4 (`p4`) | `!` | 1 low |
| 0 | | 0 none |

MCP cannot parse sigils in names or `capture_text`. Remove them and send `priority`.
`capture_text` shares one priority across items. For different priorities, use separate `capture` ops.

- `write_events` create/update and `manage_inbox` capture/capture_text/update
  accept a live `projectId` and `priority` (0–4, never `null`).
  Omission means no project and 0 on creation or capture. Updates keep omitted fields.
  `projectId:null` clears the project and keeps the area. An empty `projectId` string gives `validation`.
- A project link sets its area even over a manual choice, unless the same op supplies `areaId`.
  A project without an area keeps the row's area. This includes occurrences and `scope:"future"`.
  Inbox AI leaves the area alone on items with a project.
- An occurrence fork inherits the series project and priority. `shift` keeps both. An unlink (`calendarId:null`) accepts both.
  On an occurrence or future split, `priority:0` and `projectId:null` clear only that part.
  Undo restores both and any area the project set.
- Unknown, unowned, or archived projects give `not_found` `No live project with id "<id>".`
  A concurrent write gives `Project not found.` Reread `projects` or ask the user to restore with `archived:false`.
  Archived links survive `schedule`, `park`, series copies, and undo.
- See calendars.md §Providers for linked task moves and `read_only` refusals.

## Practical mapping

Use a few high-contrast area colors for life areas. For new work modes, add types within the area.
Show peak and trough placement with patterns such as `dots` for deep work,
`hatch_r` for meetings, and `horizontal` for admin (adhd-methods.md §Chronotype / energy placement).
