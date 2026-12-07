# Subscription access and refusal codes

## Access is checked on every request

The current plan is `trial`, `pro`, or `none`. An active trial or subscription
allows MCP access, including recurrence, the Inbox, focus intervals, and
microtasks. There are no free/guest feature tiers or plan-based date horizons.

A grant can outlive subscription access. When the plan becomes `none`, no
tool runs:

- The handshake, `tools/list`, and the resource reads still work.
- A `tools/call` returns a plain text result with `isError: true`, not the
  `{"error": {code}}` envelope. The text says that nothing was read or
  changed, and it gives a link that reactivates the plan. Give the user that
  link, and do not call a Reassign tool again until the user says that the
  plan is active.
- Any other request is HTTP 403, JSON-RPC error `code: -32600`, message
  “Reassign needs an active subscription.”, with error `data`
  `{code:"permission", feature:"mcp"}`.

Shorter dates, one-off events, smaller batches, and a reconnect do not bypass
it. Other 403 responses can have different causes (such as a rejected origin);
do not treat every 403 as a subscription failure.
A revoked or invalid authorization instead needs authentication/reconnection.
A new consent does not bring back a token or a code from before a revoke. The
client needs a new sign-in flow.

`write_events` `reflect` and `review_day` `confirm` require a past date in the
user's timezone, even if today's event has ended. Today or a future day is a
`validation` error, not a reason to upgrade. `discard` works on any day.
A `discard` of a day with nothing recorded returns `noop:true`, empty
`updated` / `deletedIds` arrays, and no `undoToken`.

## Tool refusal codes

| code | what it means | next action |
|---|---|---|
| `permission` | a plan gate or an action restriction, such as parking a recurring, sleep, reviewed, or not-owned event | relay the message; offer an upgrade only for a plan gate |
| `scope` | the connection lacks this OAuth scope | reconnect with the needed permission |
| `read_only` | the event or requested field is not writable here, including a recurring task's planned date/window, or a project change that a linked task cannot follow | use the calendar or task app that owns it; for a `revoked` source, the user reconnects it in the app. Relay the message: it names an unreadable calendar or an Apple source with no iPhone (the user opens the Reassign app on the iPhone). Health event: the user changes the record in the health app. Project move: relay the reason; it is not an access problem (calendars.md) |
| `conflict` | the requested time is taken, a category name or an id is already in use, a project delete hits a task list or Linear project that feeds it, or a short busy state blocks the write | time: choose another slot. Name: reuse the id from the message, or pick another name; a project clash has no id, so find it in get_schedule `projects`. Fed project: offer archive instead. Busy state: retry once |
| `not_found` | the referenced event, item, area, activity type, project, day, or token does not exist; a third-party AI client names, in a `write_events` or `delete_events` op, a Health event that it cannot see (the Health sharing for AI setting in the app is off); a new link names an archived project; a split `linkId` or a `publishCalendarId` list does not feed the project; or a relink `linkId` is not a Linear project | re-read and resolve the target. `No live project with id "<id>".`: re-read `projects`, or ask the user to restore the project (`archived:false`, taxonomy.md §Projects) |
| `stale` | an `undo_changes` token whose rows changed again after the write; or an undo that would bring back a focus session while another session is live | the undo changed nothing; tell the user. Do not retry a token whose rows changed. For a live session, the token stays active: the user finishes that session, then you undo again |
| `validation` | arguments are invalid, contradictory, or use an old field name or format; or a category delete with live links omits `reassignToId` | correct them. For a category delete, use the user's reassignment choice or ask if it is missing (taxonomy.md §Deleting safely) |
| `rate_limited` | an abuse/request budget was exceeded | keep the draft and wait as directed |
| `internal` | a backend operation failed | inspect the result before a bounded retry |

There is no `ambiguous` error code. `find_event` reports an event tie as the
`ambiguous: true` field; ask the user which event they meant. That flag does
not cover its `inbox` matches; resolve any unclear Inbox target too.
`batch_rejected` is only the top-level code of a rejected batch whose failed
rows disagree; a batch row never carries it. `unauthorized` is a REST code; a
tool result never carries it.

Do not offer an upgrade for `scope`, `read_only`, or `rate_limited`. Repeating
the same denied call cannot fix account access, scopes, or ownership.

## Where the code lives

- A batch row is `{index, status: "ok" | "error" | "skipped", result?, error?,
  reason?, warnings?, notes?}`. A failed row has `error: {code, message,
  conflicts?, nearestSlots?, issues?, feature?, conflictingRows?,
  conflictingRowsTruncated?, usage?, reassignTargets?}`.
  A time `conflict` names each clash (the stored `id`, or
  `batchIndex` for a clash inside the same call) and offers `nearestSlots`.
- A successful event-write row can carry `warnings:["classification_pending"]`
  when it queued AI classification and the account permits it. The write landed,
  but eligible area, activity type, kind, or energy fields may change after the
  reply. Native creates protect their kind, including default `blocking`, and
  explicit non-null categories; manual choices stay protected (taxonomy.md).
  Re-read when those values matter; the warning does not promise a change or
  give a completion time.
- An `ok` row can also carry the group warnings `group_misfit` and
  `left_group`, and `notes` (plain lines for the user). The write landed.
  See groups.md §Warnings.
- A whole-tool failure uses `isError:true` and one text block. The text is
  the JSON envelope `{"error": {"code", "message", ...}}`, with optional
  diagnostics below, also for the prose tool `show_day`.
  `_meta["reassign/error"].code` repeats the code when the client exposes it.
- Arguments that fail a tool's input schema get the same JSON envelope, with
  code `validation` and `issues`. A bad op inside `ops` or a category array
  is a `validation` row instead. An old `includeBacklog`, `backlog*` key, or
  `reassignTo` gets a hint in the message that names the new key or tool.
  Other old keys, such as `submissionId`, and old op names, such as Inbox
  `remove`, get no hint. A
  `write_events` op `delete` or `clear` gets "To remove events, use
  delete_events." Correct the arguments. For `get_schedule`,
  `includeWeather:true` and `includeEnergy:true` each need `from` = `to`;
  `weatherLocation` needs `includeWeather:true`. A `to` before `from` fails
  with "`to` must be on or after `from`.", and a range of more than 366 days
  with "Range too wide (max 366 days)."
- Schema caps: most id fields are 255 characters or less;
  `mirrorCalendarIds` takes 20 ids or less, and `mirrorStyles` 20 keys or
  less. A `find_event` `query` and a `weatherLocation` are 200 characters or
  less.
- A rejected batch (no op applied) is the second `isError:true` shape. Its
  text is `{"error": {"code", "message"}, "timezone"?, "results"}`, so the rows
  are still there. `error.code` is the code that the failed rows share, or
  `batch_rejected` when they differ. `_meta` carries a code only when the rows
  share one. Mixed failures have no single remedy: inspect each row.
- HTTP/JSON-RPC transport failures happen outside these tool envelopes.
- Current tool schemas include neither `llm_model` nor `conversation_id`. Model
  capture is disabled, and a result has only its own content block. Refresh
  stale tool schemas and omit these fields from calls.

### Structured diagnostics

- `issues` has up to 20 `{path, message, expected?}` entries. A path is an
  array of field names/indexes relative to the failed op; the row's `index`
  identifies that op. Top-level issues use paths relative to the body/query.
  `expected` names a known type or format, such as `uuid`, `YYYY-MM-DD`, or
  `YYYY-MM-DDTHH:MM`; semantic failures may omit it. Use these details to fix
  the named input instead of retrying the same call.
- A caller-supplied `write_events` create `id` must be a UUID. Omit it for a
  server-generated UUID. Invalid IDs fail per-op validation before writing,
  also with `dryRun:true`. Occurrence IDs and checklist item IDs keep their
  own formats; copy them from reads.
- Entitlement refusals can include `feature`, such as `calendar_sync`, `mcp`,
  or REST's `api`. An Inbox capture with an explicit list and no sync access
  is `permission` with `feature:"calendar_sync"`; an unusable list is
  `validation`. A `permission` code alone does not establish a plan problem.
- Stale undo stamp mismatches can include `conflictingRows` and
  `conflictingRowsTruncated`; see §Undo.
- A refused `manage_categories` delete of an entry that items use can include
  `usage` and `reassignTargets`; see taxonomy.md §Deleting safely.

## Batches and retries

`write_events`, `delete_events`, `manage_inbox`, and `manage_categories` are
atomic by default: a refused op prevents the batch from landing. The valid ops
of a rolled-back batch are `skipped` rows with a `reason`; only the failed ops
are `error` rows. A replayed `requestId` create stays an `ok` row with its
stored event, because it writes nothing (§Retry after an uncertain result).
With `partial:true`, inspect the rows and retain successes.
An op that is not valid is an `error` row with `validation`, not a failure of
the whole call. A batch whose writes landed is never rejected, also when the
read-back of a row fails (an `internal` row).

Applied `write_events` / `delete_events` results read stored state after the
whole batch commits. A later op, such as a future-series split, can affect an
earlier op's returned event. These are not intermediate per-op snapshots or
a guaranteed common transaction-time snapshot. Dry runs do not read committed
results.

### Check event ops without applying them

`write_events` accepts optional top-level `dryRun:true` with the usual `ops`.
Use it when checking a proposed batch would help; it is not a required step for
an already authorized write. It still needs the connection's `events:write` scope.

- The server plans the ops against existing events and each other, without
  changing data or issuing an undo token. A valid op returns `status:"skipped"`
  with `reason:"Dry run: this op is valid and was not applied."`; it has no
  created/updated event result.
- Invalid ops retain their usual `error` rows, including `conflicts` and
  `nearestSlots` when applicable. All-valid dry runs succeed with skipped rows;
  any failed op makes the dry run an `isError:true` rejected batch. Inspect the
  reasons and errors instead of treating every skipped row as a rollback.
- To apply the authorized ops, send them again without `dryRun:true`. The
  server checks current conflicts again; a dry run reserves no time and has no
  commit token. `delete_events` and `manage_inbox` do not accept this flag.

### Retry after an uncertain result

For an uncertain write outcome, read the affected schedule or Inbox before a
retry. Do not blindly repeat creates. A limited retry is appropriate for a
transient failure. If it fails again, keep the intended change/draft, explain
the blocker, and do not loop.

- A `write_events` `create` can carry a `requestId` (1 to 128 characters).
  The same key and the same content within 60 s write nothing. The row is
  `ok`, with the stored event as `created`, and it adds no undo. Other
  content, or an event that is gone or undone, makes a new event. One key on
  two creates of one batch is `validation`. A `dryRun:true` call neither
  replays nor records a `requestId`.
- A `conflict` "A concurrent call with the same requestId ..." means: send
  only that create again within 60 s, with the same key and content. Do not
  send an `ok` row again. Send a `skipped` row again only when a read shows
  that it is not there.
- For feedback, keep `requestId` (a UUID) and the content. Reassign does not
  send the same report again within 24 hours. The same `requestId` with other
  content within 24 hours is `validation`: use a new UUID for a new report.

## Undo

`write_events`, `delete_events`, `manage_inbox`, `manage_categories`, and
`review_day` return one `undoToken` and `expiresAt` (30 minutes) when an undo
receipt is recorded. A call that changed nothing, or a rejected batch, has no
token. Missing undo fields alone do not prove a no-op. The server records undo
after the change lands. When that record fails, the change stays and the result
has no `undoToken`: tell the user that this change has no undo. `undo_changes` takes
`tokens` (1 to 20) and returns only per-token `results`, in the order of
`tokens`; an undo cannot itself be undone. It undoes the newest write first, so
the token order does not matter. A token reverts one time: a second `undo_changes` of
it is a `validation` row ("Nothing to undo for this token"). A token past
`expiresAt` is a `validation` row ("The 30-minute undo window has passed; the
change stays."). A malformed token is `validation`, and a well-formed unknown
token is `not_found`. Do not retry these tokens. When a calendar
sync sends the same change at that moment, the undo row fails with `conflict`
and changes nothing: retry it after a moment. The undo of a `mode: "delete"`
cancels the task delete while it waits. After the delete reached the task
app, the undo row is a `conflict`: the task is gone, and a retry cannot help.

A token is `stale` when a row that its write touched changed again later (a
move, a park, a delete, a sync edit, a project or priority change), or when it
would delete a category that a later write uses. A project undo has more
stale cases (taxonomy.md §Projects, Undo). An undo that
brings back a hidden shared default is also stale when a visible category now
has its name. The undo then changes nothing and leaves the token active.
Tell the user, and offer to edit the current state instead. A sync that only
stores the same values again does not make a token stale.

Stamp mismatches include up to 50 `conflictingRows: [{entity, id, reason}]`
from the user's receipt. Reasons are `changed`, `deleted`, or `newly_present`;
`conflictingRowsTruncated:true` means more blockers were omitted. Use those
rows to explain what prevents undo. A stale token from before stamp tracking
has no invented row IDs; not every stale refusal has this list.

Each undo row result is `{reverted, restored, removed, voided,
occurrenceRestored?}`. The four counts are always there (0 when none);
`reverted` = `restored` + `removed` + `voided`. `occurrenceRestored` is there
only when it is above 0.

## Stale connector catalogs

Fresh `tools/list` is authoritative for the deployed catalog. `get_schedule`
requires `from` + `to`; `send_feedback` requires `reports`. Old date/default
forms and standalone feedback fields are not aliases. If the connector still
lists removed names such as `schedule`, `confirm_schedule`, `manage_backlog`,
or `undo`, refresh its catalog and compare it with fresh discovery.

Server discovery identifies the contract release and, when available, the
serving commit. Use that identity to distinguish a deployment mismatch from a
stale host catalog. A version change does not itself refresh the host's cache;
do not send removed tool names as a workaround.
