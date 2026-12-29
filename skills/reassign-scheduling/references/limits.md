# Subscription access and refusal codes

## Access is checked on every request

MCP checks the plan on every request. `trial` and `pro` grant access to all features,
including recurrence, the Inbox, focus intervals, and microtasks.
No free or guest tier, separate feature gates, or plan date limits apply.
A lapsed trial gives no free account. A grant can outlast access.

With `none`, no tool runs.

- The handshake, tool list, and resource reads still work.
- Tool calls return plain text with `isError: true` instead of `{"error": {code}}`.
  They read and change nothing. Share the reactivation option.
  Stop all Reassign calls until the user says the plan is active.
- Other requests fail with status 403 and JSON-RPC error `code: -32600`.
  The message says “Reassign needs an active subscription.” in the user's language.
  Error `data` gives `{code:"plan_required", feature:"mcp"}`.

Shorter ranges, one-offs, smaller batches, another tool, and reconnection cannot restore access.
Other causes of 403 include a rejected origin. Check the cause.
Invalid or revoked authorization requires a new sign-in.
Fresh consent cannot restore a revoked token or code.

`write_events` `reflect` and `review_day` `confirm` require a past date in the user's timezone.
Today and future days give `validation`, even after today's event ends. Never offer an upgrade for this.
For `discard`, see reflection.md §Past-day review.

## Tool refusal codes

| code | what it means | next action |
|---|---|---|
| `permission` | Plan or action restriction, such as a refused `park` (inbox.md) | Relay the message. Offer an upgrade only for a plan restriction. |
| `scope` | The connection lacks the OAuth scope | Reconnect with the necessary permission. |
| `read_only` | Protected event or field, recurring task dates, or an unsupported project move | Relay the reason. Use the owner's calendar, task app, or health app. See calendars.md for unreadable calendars, `revoked` sources, and Apple without an iPhone. |
| `conflict` | Occupied time, duplicate name or id, project deletion with a task list or Linear feed, or a busy state | Time: choose another slot. Name: reuse the id in the message or pick another name. A project clash gives no id. Find it in `get_schedule` `projects`. Project with a feed: offer an archive instead. Busy state: retry once. |
| `not_found` | Absent event, item, area, type, project, day, or token. Also Health ids hidden from third-party AI clients (Health sharing with AI off), new links to archived projects, or invalid `linkId` or `publishCalendarId` (taxonomy.md §Projects). | Reread and resolve the target. For an archived project, reread `projects` or ask the user to restore it (`archived:false`). |
| `stale` | Later changes to rows or an undo that would restore focus during another live session | Tell the user that nothing changed. Never retry for changed rows. For live focus, the token stays active. Retry after the user ends the session. |
| `validation` | Invalid or contradictory inputs, old keys or formats, or absent `reassignToId` for live links | Correct inputs. Use the user's choice or ask if absent (taxonomy.md §Deleting safely). |
| `rate_limited` | Abuse or request limit | Keep the draft and wait as directed. |
| `internal` | Backend failure | Inspect the result before a limited retry. |

`find_event` returns `ambiguous:true` for event ties. Ask which event the user meant.
Resolve unclear Inbox targets separately. The flag is a result field. No `ambiguous` error code exists.
Only a rejected batch with different row codes gets top-level `batch_rejected`.
No row uses it. Only REST uses `unauthorized`.

Never offer an upgrade for `scope`, `read_only`, or `rate_limited`.
A repeat cannot fix access, scope, or ownership.

## Where the code lives

- A batch row is `{index, status: "ok" | "error" | "skipped", result?, error?,
  reason?, warnings?, notes?}`. A failed row has `error: {code, message,
  conflicts?, nearestSlots?, issues?, feature?, conflictingRows?,
  conflictingRowsTruncated?, usage?, reassignTargets?}`.
  A time `conflict` names each clash (the stored `id`, or
  `batchIndex` for a clash inside the same call) and offers `nearestSlots`.
- A successful event-write row can carry `warnings:["classification_pending"]`
  when it queued AI classification and the account permits it. The write succeeded.
  Eligible area, activity type, project, kind, or energy fields can change later.
  See taxonomy.md §Manual choices and AI classification for protected fields.
  Reread if those values matter. The warning promises no change or completion time.
- An `ok` row can also carry the group warnings `group_misfit` and
  `left_group`, and `notes` (plain lines for the user). The write succeeded.
  See groups.md §Warnings.
- A whole-tool failure uses `isError:true` and one text block. The text is
  the JSON envelope `{"error": {"code", "message", ...}}`, with optional
  diagnostics below, also for the prose tool `show_day`.
  `_meta["reassign/error"]` repeats `code` when the client exposes it.
- Arguments that fail a tool's input schema get the same JSON envelope, with
  code `validation` and `issues`. A bad op inside `ops` or a category array
  is a `validation` row instead. Only `includeBacklog`, old `backlog*` filters, and `reassignTo` get replacement hints.
  For `backlogQuery`, use `find_event`. Expect an unknown-key error for `submissionId`
  and an unknown-op error for `manage_inbox` `remove`, both without hints.
  A `write_events` op `delete` or `clear` gets "To remove activities, use
  delete_events." Correct the arguments. For `get_schedule`,
  `includeWeather:true` and `includeEnergy:true` each need `from` = `to`.
  `weatherLocation` needs `includeWeather:true`. A `to` before `from` gives
  "`to` must be on or after `from`." A range above 366 days gives "Range too wide (max 366 days)."
- Most ids accept up to 255 characters. `mirrorCalendarIds` accepts at most 20 ids
  and `mirrorStyles` at most 20 keys. A `find_event` `query` and `weatherLocation`
  each accept up to 200 characters.
- A rejected batch applies no ops. It returns `isError:true` and
  `{"error": {"code", "message"}, "timezone"?, "results"}`.
  Top-level `error` gives the shared row `code` or `batch_rejected` for different codes.
  `_meta` gives a code only if all failures share one. Inspect each row for a remedy.
- Transport failures happen outside these tool envelopes.
- Current tool schemas include neither `llm_model` nor `conversation_id`. The server
  records no model. Each result has only its own content block. Refresh
  stale tool schemas and omit these fields from calls.

### Structured diagnostics

- `issues` lists up to 20 `{path, message, expected?}` entries.
  Each `path` lists names or indexes relative to the failed op at the row's `index`.
  Top-level paths start at the body or query.
  `expected` names a type or format such as `uuid`, `YYYY-MM-DD`, or `YYYY-MM-DDTHH:MM`.
  Semantic errors can omit it. Fix the indicated input before a retry.
- For `write_events` `create`, supply a UUID `id` or omit it for automatic generation.
  Invalid ids fail per-op validation before writes, even with `dryRun:true`.
  Copy occurrence and checklist ids from reads. Each uses its own format.
- Access errors can include `feature`, such as `calendar_sync`, `mcp`, or REST's `api`.
  Inbox capture with an explicit list without sync access gives `permission` with `feature:"calendar_sync"`.
  An unusable list gives `validation`. Never infer a plan issue from `permission` alone.
- For `conflictingRows` and `conflictingRowsTruncated` on stamp mismatches, see §Undo.
- For `usage` and `reassignTargets` on refused `manage_categories` deletes, see taxonomy.md §Deleting safely.

## Batches and retries

`write_events`, `delete_events`, `manage_inbox`, and `manage_categories` default to atomic writes.
One refusal prevents all changes. Failed ops return `error`. Invalid ops give row-level `validation`.
Valid ops return `skipped` with a `reason` after rollback.
A `requestId` replay keeps `ok` and the stored event because it writes nothing.
Use `partial:true` to retain successes. Inspect all rows.

After a commit, even an `internal` error on readback cannot reject the batch.
`write_events` and `delete_events` read stored results after the full commit.
Later ops such as a future split can change earlier results.
Do not assume intermediate snapshots or one common snapshot at commit.
Dry runs omit committed results.

### Check event ops without applying them

`write_events` accepts optional top-level `dryRun:true` with the usual `ops`.
Use it if a check helps. Authorized writes require no dry run.
Dry runs still require the connection's `events:write` scope.

- The server checks ops against stored events and each other without changes or undo.
  A valid op has `status:"skipped"` and `reason:"Dry run: this op is valid and was not applied."`
  It returns no created or updated event.
- Invalid ops keep their `error` rows with `conflicts` and `nearestSlots` where applicable.
  All valid ops give success with skipped rows. Any failure rejects the batch with `isError:true`.
  Inspect reasons and errors. A skipped row need not indicate rollback.
- Resend authorized ops without `dryRun:true` to apply them. The server checks conflicts again.
  A dry run reserves no time and issues no commit token.
  `delete_events` and `manage_inbox` refuse the flag.

### Retry after an uncertain result

If a write outcome is uncertain, read the affected schedule or Inbox before a retry.
Never repeat creates blindly. A transient failure can warrant a limited retry.
On another failure, keep the intended change or draft, explain the obstacle, and stop.

- A `write_events` `create` can carry a `requestId` (1 to 128 characters).
  The same key and the same content within 60 s write nothing. The row is
  `ok`, with the stored event as `created`, and it adds no undo. Other
  content, or an event that is gone or undone, makes a new event. One key on
  two creates of one batch is `validation`. A `dryRun:true` call neither
  replays nor records a `requestId`.
- On `conflict` "A concurrent call with the same requestId ...", retry only that create.
  Use the same key and content within 60 s. Do not
  send an `ok` row again. Send a `skipped` row again only when a read shows
  that it is not there.
- For feedback, keep `requestId` (a UUID) and the content. Reassign does not
  send the same report again within 24 hours. The same `requestId` with other
  content within 24 hours gives `validation`. Use a new UUID for a new report.

## Undo

`write_events`, `delete_events`, `manage_inbox`, `manage_categories`, and `review_day`
return one `undoToken` and `expiresAt` (UTC, 30 minutes) per receipt.
A no-op or a rejected batch has no token. A missing token alone cannot prove a no-op.
The server records undo after the write. If that fails, the change stays and the result has no `undoToken`.
Tell the user that this change has no undo.

`undo_changes` accepts 1 to 20 `tokens`. It reverses writes newest first regardless of input order.
It returns only per-token `results` in input order. You cannot undo an undo.

- A second use gives `validation` ("Nothing to undo for this token").
  Expiry gives `validation` ("The 30-minute undo window has passed; the change stays.").
  Malformed tokens give `validation`. Well-formed unknown tokens give `not_found`.
  Never retry these tokens.
- Concurrent sync of the same change gives `conflict` without changes.
  Retry after a moment.
- Undo cancels a pending `mode:"delete"` task deletion.
  After delivery, expect `conflict`. The task is gone. A retry cannot help.

A token becomes `stale` if a later change affects a row the write touched.
Examples include a move, park, delete, sync edit, or a project or priority change.
A sync that stores identical values leaves the token valid.
Undo also gives `stale` if it would delete a category a later write uses.
The same applies if a visible category took the name of a hidden default that undo would restore.
See taxonomy.md §Projects for project cases.

A stale undo changes nothing and keeps the token active.
Tell the user and offer to edit the current state.
Stamp mismatches give up to 50 `conflictingRows:[{entity, id, reason}]` from the receipt.
The possible reasons are `changed`, `deleted`, and `newly_present`.
`conflictingRowsTruncated:true` indicates more obstacles. Explain them from the rows.
Some stale results lack this list. Never invent ids for tokens that predate stamps.

Each undo row gives `{reverted, restored, removed, voided, occurrenceRestored?}`.
The first four counts always appear (0 for none).
`reverted` = `restored` + `removed` + `voided`. Only positive `occurrenceRestored` counts appear.

## Stale connector catalogs

A fresh tool list is authoritative for the deployed catalog. `get_schedule`
requires `from` + `to`. `send_feedback` requires `reports`. Old date/default
forms and standalone feedback fields are not aliases. If the connector still
lists removed names such as `schedule`, `confirm_schedule`, `manage_backlog`,
or `undo`, refresh its catalog and compare it with fresh discovery.

Server discovery identifies the contract release and, when available, the
commit that serves the request. Use that identity to distinguish a deployment mismatch from a
stale host catalog. A version change does not itself refresh the host's cache.
Do not send removed tool names as a workaround.
