# On-premises collaboration: PHP sync with IndexedDB

**Status:** Proposed. This plan does not change the editor or enable uploads.

## Goal and scope

Let people edit the same plan from separate browsers and locations using one
on-premises deployment. Each browser still opens, edits, autosaves and exports
from its own IndexedDB copy. The PHP service persists the latest accepted shared
revision and serves it to clients. Internet or server outages must not prevent
local saves. The server does not render 2D or 3D views.

There is no authentication. Sync is opt-in per project and the server-generated
project ID is used on both client and server to recognize which saved data
belongs to which plan. Project IDs identify storage; they do not identify or
authorize users. Existing libraries stay local until someone chooses **Publish to
server**. That choice is project-wide: once a project is published and bound to
the server, any other client that opens or connects to that project is
automatically opted into server syncing. A connecting client must not remain in
a local-only mode for that shared project merely because it did not initiate the
publish. A client can open a shared project link to create or reopen its local
replica. The first release targets small teams, with changes visible a few
seconds after a committed edit under normal conditions. Live cursors, comments,
public Internet links, native-app sync and automatic merging of overlapping
geometry edits are out of scope.

## Architecture and data boundaries

- **Browser:** Keep the [IndexedDB project library](../src/lib/services/localDatabase.ts)
  and its [stale-tab safeguards](../src/lib/services/datastore.ts). Add separate
  stores for sync bindings, last accepted snapshots and durable pending writes.
  Bind a local project to a server instance and the server-generated project ID.
  Keep local IDs independent so opening a shared project never overwrites an
  unrelated local project with the same ID. Translate only the top-level ID at
  the sync boundary; preserve floor, element and attachment identities.
- **Server:** Deploy an optional PHP-FPM service with PostgreSQL behind the
  editor's HTTPS reverse proxy. Route `/api/sync/v1/*` to PHP and leave the
  existing SvelteKit routes as they are. Store project snapshots, revision
  metadata, retry receipts and deletion tombstones in PostgreSQL, keyed by the
  same project ID sent by the client. Commit the revision check, write and retry
  receipt in one transaction. Run without Firebase or another hosted storage
  service. Do not expose or reuse the
  [loopback agent bridge](agent-bridge.md) for multi-user access.
- **Payload:** Replicate the persisted `Project` JSON, not the whole browser
  database. Preserve plan geometry, notes, photos, tracing images, custom models,
  package assets, and retained native/sibling fields. Keep thumbnails, local
  version history, undo state, preferences, credentials and other projects off
  the server. Keep each person's active floor local; the wire snapshot carries
  a valid default, independent of anyone's navigation. Do not change the
  [project package](project-package-v1.md) or [handoff](handoff-format-v1.md) formats.
- **Capacity:** Start with full snapshots and measure large, attachment-heavy
  plans before rollout. Set and document limits for request bytes, nesting,
  revisions retained, storage per project and aggregate storage. If a valid
  local plan exceeds a deployment limit, explain why sync is blocked and keep the
  entire plan editable and exportable locally. Do not drop attachments or
  retained fields to make a plan fit. If repeated attachment transfers prevent
  meeting the rollout targets, introduce content-addressed blobs in the sync
  protocol; hydrate the same complete `Project` into IndexedDB. Associate each
  blob request and stored blob with its project ID so the client and server
  never confuse attachments from different plans.

## Sync API and project identity

The service has no login, session, account or membership model. A publish request
creates a project ID; the client persists that ID with its local sync binding and
uses it in later requests. The PHP service uses the same ID as the key for all
snapshots, revisions, retry receipts, tombstones and optional blobs. This is the
only mechanism by which saved data is associated with a plan. Project IDs are not
authentication or access control: deploy access restrictions, if needed, at the
network or reverse-proxy layer outside this API.

Use TLS and private, non-cacheable responses. Access logs and metrics must not
include project contents or attachment bytes.

| Endpoint (under `/api/sync/v1`) | Contract |
| --- | --- |
| `POST /projects` | Publish an explicitly selected local plan; return its server-generated project ID and initial revision. Retry with the same client-generated request ID without creating a duplicate. |
| `GET /projects/{id}/head` | Return the current revision for the identified project without transferring the plan. |
| `GET /projects/{id}` | Return one consistent snapshot, its revision, and a strong ETag for that revision. |
| `PUT /projects/{id}` | Accept a whole validated snapshot only if `If-Match` names the current ETag. Return the committed revision and ETag. |
| `DELETE /projects/{id}` | Conditionally delete the identified project. Keep a tombstone; a stale client cannot recreate the project with a save. |

Use server-generated monotonically increasing revisions per project, not browser
timestamps. A stale conditional write returns `412`; clients fetch the newer
snapshot and reconcile. An identical retry with the same request ID returns the
original result, even if the head moved. Reject reuse of a request ID with
different content or preconditions. Document receipt retention; after it expires,
reconcile an ambiguous write against the server. If the result cannot be
established, preserve the draft and surface a conflict instead of resending it
under a new ID. Distinguish invalid project IDs, invalid plans, oversized requests
and temporary outages so only retryable failures back off automatically. PHP
validates version, structure, data limits and references without filtering
unknown fields; run shared valid and invalid fixtures against both PHP and the
browser's [project validator](../src/lib/utils/projectValidation.ts).

## Browser save and reconciliation flow

1. **Save locally first.** Extend the [save pipeline](../src/lib/stores/saveStatus.ts)
   so the project and durable sync intent commit in the same IndexedDB
   transaction. A sync worker sends only saved content at completed edit
   boundaries, not intermediate drag frames. Reuse local cross-tab coordination
   to prevent parallel workers from corrupting the pending state. Persist an
   in-flight request's exact payload, base revision, request ID and project ID
   so reloads retry it against the correct plan. New edits queue behind it and
   are never cleared by its response.
2. **Check for changes.** Poll the lightweight head endpoint for an open shared
   plan (initially every two seconds in a visible tab, with jitter and backoff).
   Refresh on reconnect and focus, and on opening a shared plan via the
   [project-opening flow](../src/lib/services/projectOpening.ts). Opening or
   reconnecting to a server-bound project establishes sync automatically,
   without a separate opt-in on that client. Use the bound project ID for every
   head, snapshot and write request. Fetch full snapshots only when needed.
   Validate incoming data before storing it. Never apply a remote update
   mid-gesture or overwrite newer unsaved edits. Persist accepted remote
   revisions and local replica updates atomically and mark their source so they
   do not get uploaded back as fresh edits.
3. **Reconcile from a saved base.** Compare the last common accepted snapshot,
   the latest local draft and the new server snapshot. First ship a safe pilot
   that detects divergent edits and offers recovery without merging. Then merge
   only when edits touch independent entities identified by stable IDs and the
   merged result passes reference and geometry checks. Treat related edits as
   one unit: for example, moving a wall and deleting an opening on that wall
   must not merge blindly. Treat overlapping edits, delete-versus-edit, and
   competing changes to ordering or opaque retained data as conflicts. Do not
   partially publish a conflicted draft or silently pick the last writer. Retry
   a safe merged snapshot against the new head; reconcile again if it races.
4. **Preserve recovery.** On conflict, show what changed, keep the full local
   draft and pause upload. Offer to keep a local copy or export it, then use the
   server version and reapply edits. On deletion, stop syncing, mark the replica
   as disconnected and keep unsent work available locally for recovery; do not
   silently republish it. Explain that deletion stops server access, not access
   to copies already downloaded.

Show **Saved on this device** separately from sync state (**Synced**, **Pending**,
**Offline**, **Conflict**, or **Disconnected**). Keep local editing and export
available when the server is down. Because there is no authentication, anyone
able to reach the service and supply a project ID can access that project's
saved data; project IDs must not be presented as secrets or proof of identity.
Do not surface an account boundary or assume browser data belongs to a user.
Maintain one Undo step per local gesture; after applying a newer remote snapshot
or rebasing, reset incompatible whole-project Undo/Redo entries with feedback
rather than letting Undo erase a teammate's edits. Restore a local
version-history snapshot as a separate copy of a shared project in v1.

## Delivery and acceptance

1. **Service and contract:** Add the PHP service, database migrations, versioned
   protocol and shared fixtures. Document same-origin deployment, project/storage
   limits, backups and restore. Test the API against a real PostgreSQL database:
   project-ID isolation, two writers against the same revision, lost responses
   and retries, malformed or oversized snapshots, and deletion races.
2. **Opt-in sync pilot:** Wire IndexedDB, the publish/open flow and the sync
   indicators. With two independent Playwright browser contexts, verify that a
   second browser can open the same project ID and see subsequent saves without
   reloading or a second opt-in, while another project ID remains isolated.
   Test offline edit/reload/reconnect, focus and tab coordination, quota
   failures, loss of a response after commit, and local saves without any sync
   server. Confirm package exports retain attachment bytes and unknown fields.
3. **Concurrent collaboration rollout:** Verify simultaneous independent edits
   converge in both browsers and in a third, fresh replica. Verify same-wall and
   delete-versus-edit conflicts preserve both versions through reload. Exercise
   remote changes during a gesture and Undo/Redo after remote apply. Set a pilot
   target of at most five seconds from server commit to change visible at the
   other foreground browser at the 95th percentile on a representative
   deployment. Measure against attachment-heavy fixtures and expected active
   session count; check that idle polls do not transfer snapshots. Monitor sync
   lag, errors, conflicts and storage usage without logging plan contents.

Back up database snapshots and revisions together and rehearse restore. On a
restore that can roll revisions back, rotate the server's sync epoch and require
clients to rediscover the head and reconcile pending drafts before uploads
resume. Keep sync disabled by default; disabling the service must stop transfers
without removing the IndexedDB plans or blocking exports.