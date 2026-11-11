# Agent task MCP endpoint

Actionables exposes task creation, scoped execution, dependency coordination,
completion, and completed-research retrieval through a loopback MCP endpoint.
The default is `http://127.0.0.1:4174/mcp`; startup can select a saved or available
alternative, and an explicit `API_PORT` takes precedence. Use the endpoint
reported by the running app. It uses stateless Streamable HTTP with JSON
responses and is disabled until a bearer token is configured.

This reference describes the checked-in implementation in
[`mcp.ts`](../apps/api/src/mcp.ts) and the shared
[contracts](../packages/contracts/src/index.ts). The canonical agent procedure
is the bundled [workflow skill](../resources/agent-integration/actionables-workflow/SKILL.md).
An installed release or already-open client can have an older tool surface.

- [Enable it](#enable-it)
- [Explicit task inspection](#explicit-task-inspection)
- [Unblock an explicitly authorized task](#unblock-an-explicitly-authorized-task)
- [Completion evidence and atomic completion](#completion-evidence-and-atomic-completion)
- [Dependency coordination](#dependency-coordination)
- [Agent workflow](#agent-workflow)
- [Find completed research](#find-completed-research)
- [Results and error recovery](#results-and-error-recovery)
- [Tool inventory](#tool-inventory)
- [Security boundary](#security-boundary)

## Enable it

Generate a token and save it in the current Windows user's environment:

```powershell
$bytes = [byte[]]::new(32)
[System.Security.Cryptography.RandomNumberGenerator]::Fill($bytes)
$token = [Convert]::ToBase64String($bytes).TrimEnd("=").Replace("+", "-").Replace("/", "_")
[Environment]::SetEnvironmentVariable("ACTIONABLES_MCP_TOKEN", $token, "User")
$env:ACTIONABLES_MCP_TOKEN = $token
Remove-Variable token,bytes
```

Restart Actionables after setting the token. The normal API shutdown also
closes the MCP endpoint; no separate MCP process is created. First-run setup and
**Settings → Actionables agent integration** show the effective API origin, MCP
endpoint, and whether the route is enabled. They never display the token.

Setup and Settings report `Disabled` until a non-empty token is configured.
The URL is not usable until Actionables is restarted with that token, and it
only accepts loopback connections. Do not print, paste into task records, or
commit the token.

Configure Codex globally in `%USERPROFILE%\.codex\config.toml`:

```toml
[mcp_servers.actionables]
# Use the effective endpoint reported by Actionables.
url = "http://127.0.0.1:4174/mcp"
bearer_token_env_var = "ACTIONABLES_MCP_TOKEN"
enabled = true
required = false
```

Restart Codex so it reads both the global configuration and user environment.
If a saved API port later becomes unavailable, Actionables selects and persists
a new endpoint. Startup narrowly replaces the old URL only when the Actionables
entry still matches the previously managed configuration, preserves unrelated
`config.toml` bytes, and tells you to restart Codex. Matching configuration is
byte-idempotent. Malformed, ambiguous, or user-managed Actionables entries are
not overwritten; follow startup's manual-review guidance to set the reported
replacement endpoint and then restart Codex. If `API_PORT` is explicitly
customized outside this startup flow, use the effective endpoint reported by
Actionables and review the Codex entry before restarting.

The Codex instructions and Actionables workflow skill are separate, optional
files. First-run setup and **Settings → Actionables agent integration** can
install either or both with explicit consent. See
[Windows setup](windows-setup.md#optional-codex-instructions-and-workflow-skill)
for their target paths and conflict-safe behavior.

When upgrading, review the workflow skill's update status in that Settings
section. Recognized unmodified older revisions can be upgraded; customized
skills require manual review. If new tools are absent, verify the installed
release and refresh the client's MCP discovery or restart Codex before treating
the source documentation as its live contract.

The nested-subtask database migration upgrades only
the exact previous built-in relationship-auditor prompt, increments its settings
version, and preserves custom prompts and other settings. Existing custom Codex
start templates are also preserved. Review any custom instructions for obsolete
direct-child-only guidance; keep the original root as `workItemId` and the
immediate parent as `parentId`.

## Explicit task inspection

`actionables.inspect_task` accepts one public `id`, including a nested child,
without a claim or thread identity. It returns the original `workItemId`,
immediate parent, status, readiness, archive state, non-secret ownership and
availability reasons. `permittedTransitions` describes lifecycle options; all
normal ownership, dependency and validation checks still apply to mutations.

Set `includeDescendants: true` only for an explicitly authorized parent inventory.
It includes blocked, claimed and terminal descendants, never siblings. Set
`limit` (1–100), then pass `nextAfterId` as `afterId` with unchanged options until
null. Each page reflects current state. Archive inclusion is explicit through
`includeArchived: true`. Unresolved prerequisite IDs are capped at 100; compare
`unresolvedDependencyCount`. Reads never clean up expired claims or change records.

## Manual deferral and resumption

Deferral preserves the current lifecycle status and applies only to the selected
task. It does not defer descendants, satisfy dependencies, or schedule automatic
resumption. Task summaries and compact detail expose `deferredAt`; a non-null
value means manual resumption is required. Explicit inspection reports
`unavailableReasons: ["deferred"]` alongside any other applicable reasons and
offers no lifecycle transitions until the task resumes.

Use `actionables.defer_task` with the claimed task's `id`, current `version`,
and secret `claimToken`. The transaction records deferral and releases only that
valid claim. The receipt returns the preserved status, timestamp, new version,
and `claimReleased: true`. Do not reuse the released claim token.

Find deferred tasks using `actionables.list_tasks` with `view: "deferred"` and
the explicit top-level `workItemId`. Follow `hasMore` as for other bounded task
lists, or inspect a known task directly. `view: "available"` excludes deferred
tasks, and `claim_task` rejects them with `DEFERRED`.

When resumption is authorized, call `actionables.resume_task` with `id`, its
original `workItemId`, and the exact inspected `version`. It rejects stale,
archived, terminal, or actively claimed work and leaves the resumed task
unclaimed. Continue through the normal list/claim workflow; readiness, manual
blockers, and dependencies still apply. Inspect authoritative state before
retrying an uncertain defer or resume operation.

## Completion evidence and atomic completion

`actionables.get_completion_view` combines the claimed task's outstanding
machine requirements and planned checks with descendant status, Resolution and
all retained validation, newest first. Each record preserves its outcome,
qualification, timestamp and explicit supersession IDs; a nonpassing count
keeps Failed/Partial history visible alongside accepted reviews. Historical
failures alone do not change completion eligibility. Pages contain task-labeled native values or text chunks,
at most 40 items and 8,000 serialized item characters. Keep version, claim token,
contentHash and archive option across nextOffset pages. Related evidence changes
invalidate partial results. Archived descendant evidence needs includeArchived;
unfinished archived work still contributes to parent blockers. This read makes
no changes, including expired-claim cleanup. Child results do not prove the
parent's own acceptance criteria or live checks.

When every attached descendant is Done or Dismissed, an open parent reports
`parentAcceptancePending: true`. Remaining requirements include unfinished
parent research and readiness, blockers, Resolution and current validation.
`affectedDependentCount` counts open tasks still waiting on this parent;
their references are paged as native `blocks` items with the parent's checks.
These references do not authorize work on those dependents. Active context
reads also accept `fields: ["blocks"]`.

The dashboard shows **Children complete · Parent acceptance pending** with
the parent's checks and waiting tasks. Its existing Codex launch becomes a
parent-acceptance prompt, gated by claim, archive and blocker state. It reads
current completion context after claiming; unfinished research stays open.
Sequential child prompts continue parent acceptance only if the user's
existing authorization includes that phase; otherwise they hand off its
remaining checks. Neither display nor prompt automatically completes a parent.

![Parent acceptance checks and a waiting dependent in an isolated browser fixture](images/parent-acceptance-2026-10-12.png)

`actionables.complete_task` saves Resolution, optional actual Passed validation,
the normal Done transition and claim release in one transaction. Existing
qualifying evidence may be used when validation is omitted. Failed/Partial
results belong in separate validation records while the task stays open. Any
rejected completion rolls back its proposed changes. Lifecycle, current
validation, descendant, archive, ownership and version guards remain in force.

Supply one stable UUID per intended completion. Identical authorized retries
return a persisted receipt without duplicate evidence or activity, even after
claim release, only while the final task state remains unchanged. Changed input
or later state requires reconciliation. Internal completion failures may allow
one identical retry through retryMode; keep its key and arguments unchanged.
No plaintext claim credential is stored in the completion receipt or audit.
Individual update, validation, transition and handoff tools remain supported.

## Dependency coordination

`actionables.create_dependency` and `actionables.remove_dependency` reuse the
dashboard's dependency operations. Supply a claimed coordinator's `id`, original
`workItemId`, `claimToken` and `version`, plus explicit `dependentId`,
`dependentVersion`, `prerequisiteId` and `prerequisiteVersion`. Both endpoints
must be in that coordinator's subtree, including itself. Removal also requires
`reason`. These operations preserve cycle and endpoint version checks, reject
archived endpoints and another agent's live ownership, and write existing
endpoint audits plus coordinator provenance in the same transaction.

The receipt reports the persisted edge ID/removal state, endpoint versions,
dependent blocker count and renewed coordinator lease. Use the returned versions
for the next mutation. On uncertain delivery inspect both endpoints first;
stale/duplicate retries cannot create another edge. Use real prerequisite edges
for authorized splits; keep preferred ordering between independent tasks as prose.

## Agent workflow

Codex supplies its technical thread ID in MCP request metadata. Actionables
derives claim ownership and creator provenance from that host metadata; agents
do not supply or invent an `agentId`.

Initialization sends concise coordination safeguards, because some hosts repeat
server instructions beside every tool. For history-only reads, use
`resources/read` with `actionables://completed-history` on the connected server.
This resource is sufficient: it derives the scope/error and completed-research
sections from the canonical skill without requiring lifecycle instructions.
For task coordination, read `actionables://workflow` through MCP, or the installed
skill when filesystem reads are allowed. Resource URIs are not file paths.
Discover tool names first and inspect
only the needed schemas; avoid dumping all descriptions. Resource reads require
the same authenticated MCP connection and do not read or mutate task state.

The full workflow directs agents to use this sequence:

1. List `mine`.
2. When the user authorizes one new task, call `actionables.create_task` with one caller-generated idempotency UUID, a deliberate priority other than `Unset`, an effort estimate other than `Unknown`, and at least one meaningful tag. For 2–25 authorized tasks, call `actionables.bulk_create_tasks` with `mode: "preview"` first; correct every reported item failure, then submit the explicit items with `mode: "apply"`. Every item needs its own caller-stable idempotency UUID. Keep it for corrections to the same intended task; use a new UUID only for a different task. For a top-level task, either provide the three existing scope IDs or provide the local Git `repositoryPath` with `ensureScope: true`. For a subtask at any depth, provide the original top-level Actionable as workItemId and its intended immediate parent as parentId; the parent must belong to that work item. Omit placement fields. Reuse a UUID only for an exact retry.
3. Resolve the explicitly identified feature or bug's top-level `workItemId`; `inspect_task` can resolve it from a supplied nested task ID without a claim. If no owned task matches and no work item was supplied, continue the user's work without claiming or listing `available`, and report the missing tracking scope. Otherwise list `available` with that `workItemId`. A scoped response with `workItem.terminal: true` and empty `items` is a successful final-state read, not a discovery failure.
4. For a known Done or Dismissed task, inspect it with `get_task` using the top-level `workItemId` and do not claim it. Otherwise claim the exact listed active version with the same `workItemId`. An explicit unblock request may use the inspected version as described below.
5. After every composed tool call, inspect `isError`. If it is true, stop before reading success fields or issuing dependent mutations and preserve the structured error. Treat `retryMode` as authoritative: repeat the exact call once only for `same_request`; correct arguments before a new call for `after_input_change`; satisfy the structured `recovery` and wait until any `recovery.retryAt` for `after_state_change`; and stop for `never`. Retain `correlationId` when diagnostics are needed. `retryable` and `nextAction` remain only for legacy compatibility. An awaited MCP tool error is a resolved result, not necessarily a thrown exception.
6. Start from compact detail and inspect `task.truncation.reconciliationGuidance`. For claimed active work, prefer `actionables.get_task_context` with its exact version and claimToken. Follow nextOffset with the first contentHash until complete. Native values and labeled text chunks cover scope, research, planned validation, references and relationships together; fieldCounts identifies empty fields. No JSON-fragment assembly is needed. Terminal lifecycle detail and older servers retain `get_task_detail` with their existing field-by-field JSON contract. Discard partial results on version or authorization failures and reconcile before continuing. Do not advance or edit until critical fields are complete; absent guidance, normal flow may continue.
7. If the owning thread loses the returned token, list `mine` and call `actionables.recover_task_claim` with the listed version.
8. For a newly claimed Inbox task, transition to `Researching` before investigation.
9. Before transitioning to `Ready` or advancing Ready to `In progress`, inspect the latest `readiness.requiredForReady` and `permittedTransitions`. Ready requires non-empty finding, description, Research, and planned validation. Supply each named missing field and do not make the transition until `requiredForReady` is empty and the target is permitted.
10. Keep a task `Researching` between turns only while additional investigation is genuinely required. Before pausing, record the findings so far, the remaining questions, and the next research step; a turn ending by itself does not require a status transition.
11. Split only when research confirms multiple independently implementable outcomes. For a task at any depth, keep that task as the coordination record and create the minimum child task set covering every implementation slice beneath it, using the original root as workItemId. Keep nested coordination tasks beneath their immediate parent while retaining the original root as workItemId. A single outcome remains one task.
12. Make every implementation task a narrow, complete, independently verifiable vertical slice. Do not split by technical layer, create adjacent cleanup, or duplicate scope.
13. Record the split rationale, dependency notes, and focused validation boundary in the current task and every created task. Leave created tasks unclaimed in Inbox unless further work is authorized. Use `create_dependency` for authorized, confirmed prerequisites within the claimed coordinator's subtree; use notes when a relationship cannot be recorded without broadening scope.
14. Before reporting research complete, move the task to `Ready` only when `readiness.requiredForReady` is empty and Ready appears in `permittedTransitions`. A split task at any depth remains the coordination record for its children and aggregate validation. The original top-level Actionable remains `workItemId`.
15. Transition from `Ready` to `In progress` before making implementation changes. Do not edit implementation files while the task is `Inbox`, `Researching`, or `Ready`.
16. Mutate with the latest version and secret claim token.
17. Before `Done`, review the task's own acceptance criteria and descendant evidence with `get_completion_view` when needed. Prefer `complete_task` to save Resolution, actual Passed validation, the normal Done transition, and claim release atomically. Existing qualifying validation may be reused. Individual update, validation, and transition tools remain available.
18. Never claim completion while an owned task remains `Researching`.
19. Use `actionables.handoff_task` when task content must be saved before release, and `actionables.release_task` only when no task content needs to change.
20. Only when dismissal is explicitly authorized, call `actionables.dismiss_task` for an active unclaimed task created by the same Codex thread, with its public ID and a required reason. Claimed work uses `actionables.transition_task`.

When implementation uncovers a need for more investigation, `In progress` can return directly to `Researching` with a meaningful reason. The transition is recorded in task activity; do not route through a semantically false Ready state.

Keep research proportional to the change's reach and risk. For each credible
side effect, record the affected behavior, concrete evidence linking the risk
to the proposed change, a prevention step, and a focused regression check in
planned validation. Before editing, confirm that this analysis still matches
the current code and intended change. Apply the prevention steps, refresh the
analysis when the actual diff exposes additional affected paths, and record
actual regression results and remaining uncertainty before Done. A narrow,
low-risk change needs only a brief check of its affected path; when no credible
side effect is found, state the inspected boundary without inventing risks.

A work item is one existing top-level Actionable representing the feature or bug plus all its descendants. Available discovery never falls back to unrelated pending Actionables. Create and organize the root and subtasks in the UI or with the authorized creation tool before assigning that `workItemId` to an agent session.

Available discovery returns only active, unarchived, nonterminal tasks that are
not manually blocked, have no unresolved dependency, and have no unexpired
claim. Blocking and claim eligibility are filtered before the result limit is
applied, so blocked tasks cannot hide safe work. Every scoped list also returns
`workItem` with the root ID, status, and derived `terminal` flag. Done and
Dismissed roots are valid read scopes; `mine` and `available` remain active-work
views and return empty `items` for a terminal root. Every list response includes
`hasMore`; callers must not treat `items` as exhaustive when it is true.

### Unblock an explicitly authorized task

Use `inspect_task` for the authorized ID to resolve its original `workItemId`,
current version, manual blocker excerpt, prerequisites and claim state. A manual
`Blocked` status remains excluded from available discovery and reports
`availableForClaim: false`. For this explicit unblock request, `claim_task`
accepts the inspected version when ownership, scope and dependency checks pass.
Reuse an existing claim owned by the current thread; recover its token if needed.
Never replace another thread's live claim. Claiming does not clear the blocker.

Claimed compact detail includes `manualBlocker` (null when absent). Reconcile
truncation through the existing `get_task_context` version/hash paging or
`get_task_detail(field: manualBlocker)` before deciding the blocker is resolved.
The context reader returns the full note as a value or labeled text chunks.

Call `transition_task` with a meaningful `reason` describing the verified
resolution. Use `Researching` when investigation remains, or `Ready` only when
the readiness list is empty and the target is permitted. The normal transaction
clears the manual blocker and records the reason and agent origin in activity.
Direct `Blocked` to `In progress` remains invalid; enter In progress from Ready.
Dashboard unblocking retains its existing optional-reason behavior.

Claims, unblocking and entry to In progress reject `UNRESOLVED_DEPENDENCIES`.
The server checks the current edges again at transition time, including after
ownership was acquired. Inspect blockers, wait for resolution, and reconcile the
current version before retrying. Unblocking never waives or removes an edge.
Prerequisite `Done` satisfies an active edge; `Dismissed` does not. Existing
explicit waivers and removals retain their normal meaning.

Dependency-only tasks become available when their prerequisites are satisfied;
they do not need a synthetic unblock transition. A separate manual blocker must
still be cleared explicitly. On claim expiry or conflict, re-inspect the
authorized blocked ID rather than searching unrelated available work.

Task creation returns the created task detail and records the calling Codex
thread as its creator, so an agent does not need to claim the task merely to
verify creation. For a subtask, `workItemId` identifies the original top-level
Actionable and `parentId` identifies its immediate parent at any depth beneath
that root. It inherits the parent's project, repository and worktree. Root
membership is checked again on creation retries and after moves or detachment.
Detailed records and generated Codex prompts report the actual `workItemId`.
For a
top-level task, existing scope IDs
remain supported. When `repositoryPath` and `ensureScope: true` are supplied
instead, the server verifies the local Git path, resolves its repository and
worktree roots and current branch, reuses matching active scope records, and
atomically creates any missing project, repository, or worktree with the task. The response
reports which scope records were created. Creation does not claim the new task.

`actionables.bulk_create_tasks` and `actionables.bulk_prepare_tasks` accept
only an explicit ordered list of 1–25 items: they never discover, select, or
modify unlisted work. Call each first with `mode: "preview"`; preview validates
and returns ordered per-item results without writing. Correct every reported
item failure before applying the list with `mode: "apply"`. Keep an item's UUID
when correcting the same intended task; use a new UUID only for a different
task. The whole request must satisfy the published input schema before per-item
validation begins; malformed items reject the request without applying siblings.
Application processes items in order, is non-atomic across the list, and is
atomic per item: an item failure does not roll back earlier successful items.
The compact result identifies every item as valid during preview or as created,
prepared, replayed, or failed during apply. Each item has its own caller-stable
UUID; an exact replay returns that item's prior result, while changing an
applied item using its UUID conflicts.

Bulk preparation is limited to explicit, unclaimed top-level or descendant tasks
created by the current Codex thread within the authorized `workItemId`. Use the
normal list, claim, and reconciliation workflow for pre-existing tasks. Each
bulk item supplies that `workItemId` and its current `version`; it neither
accepts nor returns a claim token. It can only take an Inbox task through
`Researching` and `Ready` after its supplied content satisfies readiness, then
releases it for normal available-work discovery. It cannot bypass scope,
hierarchy, version, or lifecycle checks, or prepare a task outside its
named work item. It cannot leave or expose a claim, or claim unlisted work. A
139-item intake therefore uses six chunks per phase.

Successful bulk preparation retains an `agent-bulk-prepared` activity containing
the idempotency receipt. This is a canonical activity type for task details,
descendant activity, and portable data. Existing receipts remain valid without
rewriting records. Prepared tasks use the ordinary claim, read, and completion
workflow, including ownership, version, validation, and descendant gates.

`actionables.dismiss_task` resolves the current version internally and reuses
the same lifecycle, reason, optimistic-concurrency, status-history, and activity
rules as other transitions. It fails closed when Codex thread metadata is
missing, the task lacks creator-thread provenance, another thread created it,
the item is archived or terminal, or it has an active claim. An expired claim
is reconciled atomically before dismissal.

`actionables.reopen_task` accepts an explicitly authorized terminal `id`, its
original `workItemId`, current inspected `version` and a meaningful `reason`.
It reuses the dashboard's audited Ready transition and completed-ancestor
reopening in one transaction. Archived affected records, active claims, stale
versions and dismissed governing ancestors reject the operation. Reopen a
dismissed ancestor explicitly first. The receipt returns all affected IDs and
versions (at most 100 per call) and the remaining dependency count. Dependencies
are preserved and no claim is acquired; continue through normal list and claim.
After uncertain delivery, inspect the task and ancestors before retrying.

Malformed arguments are rejected before SDK dispatch using the same strict
schemas as the advertised tools. The bounded `INVALID_REQUEST` response uses
the normal recovery contract, preserves public field guidance and omits raw
argument values and arbitrary keys. A valid inspection ID may yield a minimal
safe read call; the server never guesses a selected task from its root ID.

Automatic scope provisioning is explicit: `repositoryPath` alone is rejected,
and `ensureScope` cannot be combined with existing scope IDs or `parentId`.
Repository identity uses the canonical Git repository path. Worktree identity
also includes the canonical checkout path and full current branch name; its
display name uses the last branch segment. Switching branches in one checkout
creates or reuses that branch's row without moving earlier tasks. Separate
checkouts retain separate rows, even for the same branch. Detached HEAD uses the
full commit identity and a `detached-<short-commit>` display name.

Existing manually named rows are reused only when their name matches the full
current branch; unmatched legacy rows and their tasks remain unchanged. Exact
creation retries retain their original placement even after a branch switch.

Claim tokens are secret capabilities. Do not put them in chat, code, files, logs, task text, or validation evidence.

A successful `actionables.claim_task` call returns `{ task, claim }`. Read the
latest version from `task.version` and the secret token from
`claim.claimToken` for later claimed-task calls.

If that response credential is lost, `actionables.list_tasks` with
`view: "mine"` still returns the owning thread's task and current version.
`actionables.recover_task_claim` accepts that public task ID and version plus
an optional 5–120 minute lease, derives the caller from Codex thread metadata,
and succeeds only when that thread owns the unexpired claim. It atomically
replaces the stored token hash, renews the lease, increments the task version,
and returns `{ task, claim }` with a fresh token. The previous token becomes
invalid immediately; `claimedAt` is preserved while `renewedAt` and
`leaseExpiresAt` reflect recovery.

Concurrent recovery calls using the same listed version have one winner. The
winner returns the only usable credential; later calls receive
`VERSION_CONFLICT`. If the winning response is also lost, list `mine` again
and recover using the newer version. An expired claim cannot be recovered and
must follow the normal available-list and claim flow. Repeating `claim_task`
from the owning thread returns `OWN_CLAIM_ACTIVE` with `currentVersion` and
machine-readable guidance to `recover_task_claim`; other threads cannot use
the recovery operation.

After claim, the token identifies the stored agent claim. Active get and detail
reads, plus update, transition, validation, and release calls, do not repeat
`agentId`; only explicit renewal accepts a new `leaseMinutes`. Successful
mutations extend to at least the server's default renewal deadline without
shortening a later existing expiry. Omitted-duration renewal and credential
recovery follow the same rule. Explicit `leaseMinutes` sets a new duration,
including a deliberately shorter one. Leases remain finite; successful reads
do not renew them.

`actionables.get_task` and `actionables.get_task_detail` accept exactly one read
authorization. Active work uses its valid `claimToken`. Read-only inspection of
a Done or Dismissed task uses the explicit top-level `workItemId`; the server
validates that the target is the root or one descendant, rejects nonterminal
targets, and returns `terminal: true` and `archiveState` on compact terminal
detail. Archived tasks, work-item roots, and parent scopes are excluded unless
`includeArchived: true` is explicitly supplied on every terminal read. This
option is unavailable for claim-token reads.
An excluded archived terminal read returns `ARCHIVE_INCLUSION_REQUIRED` with
`retryMode: "after_input_change"`, `recovery.action: "modify_request"`, and an
`includeArchived` field error. If archived history is intended, retry that read
with `includeArchived: true`; otherwise keep the record excluded. This recovery
requires no restore or other state change. Active-work, claim, and mutation
archive failures retain their existing `ARCHIVED` recovery.
Terminal reads do not recreate or renew claims, change versions, or add activity.
Paged detail remains version- and content-hash-bound across a later reopen. A
reopen during paging returns `TERMINAL_READ_INVALIDATED`, not a retry instruction
that would reuse the now-invalid terminal scope.

### Find completed research

`actionables.search_completed_tasks` searches Done tasks across work items in
an explicit `projectId` or `repositoryId`; supplying both scope IDs restricts
results to their intersection. Supply exactly one text selector:

- `q`: one string, trimmed to 1–200 characters. It matches one contiguous,
  case-insensitive substring or phrase in a supported field, preserving the
  existing behavior.
- `terms`: 1–10 submitted strings, each trimmed to 1–200 characters. Every
  distinct term must match the same Done task, but terms may match different
  fields: title, finding, description, joined research notes, or Resolution.
  The submitted count is checked before case-insensitive deduplication. Matching
  uses locale lowercase; evidence keeps the first trimmed spelling and order.

Both selectors use literal substrings or phrases, without word tokenization,
Boolean operators, or regular expressions. For example, `q: "claim token"`
requires that phrase in one field, while `terms: ["claim token", "recovery"]`
also requires `recovery` somewhere in the same task's supported fields. These
are alternative calls, not two selectors in one request:

```json
{ "repositoryId": "repo-id", "q": "claim token" }
```

```json
{ "repositoryId": "repo-id", "terms": ["claim token", "recovery"] }
```

Omitting both selectors, supplying both, a blank or oversized value, an empty
terms list, more than 10 submitted terms, or a non-string term rejects the
request. Correct the reported input error before retrying. Dismissed and active
tasks are never history search results. Dashboard text search is unchanged.

The default `limit` is 25 (maximum 100). Each result includes `id`, `workItemId`,
title, scope, Done status, version, `archiveState`, `updatedAt`, and a bounded
`match` containing the matched field and an excerpt around the match. A `q`
response is unchanged. A `terms` response additionally includes `termMatches`,
one `{ term, field, excerpt }` for each distinct term in input order; `match`
contains the first term's evidence. Each term uses its first matching field in
title, finding, description, research, Resolution order, with an excerpt of at
most 400 characters. It does not list every occurrence or matching field.
`updatedAt` means last modification, not completion date. Results are ordered
by descending public task ID. Execute the response's `nextCall` unchanged to
continue searching; it contains the exact tool `name` and `arguments`, including
the same scope, selector (`q` or `terms`), limit, archive option and next cursor.
The selector is trimmed; `terms` retains submitted order and may retain
duplicates. Null means the search is exhausted, including an empty result.
`nextCursor` remains available for older clients; use it as `cursor` with the
same search inputs.
Each page reads current records; restart if changes during paging need to be
included. Search scans the selected completed history using ordinary text
matching; it has no relevance ranking or separate search index.

By default, directly archived tasks, tasks whose work-item root is archived,
and tasks under archived projects, repositories, or worktrees are excluded.
Use `includeArchived: true` on the search and every subsequent read to include
them. `archiveState` describes the selected task and its project/repository/
worktree inheritance; an archived work-item root may also require inclusion.
No restore or lifecycle mutation occurs.

Execute a selected result's `historyCall` unchanged to read research, Resolution
and stored source references together. It targets `actionables.get_task_history`
with the exact `id`, top-level `workItemId`, `version`, explicit `includeArchived`
and `offset: 0`. The tool is exclusively an agent MCP capability; it adds
no dashboard behavior. It also accepts a known Done or Dismissed task's version
from `get_task`. It requires no claim token or thread metadata.

History pages include `nextCall`, another `{ name, arguments }` object that can
be passed directly to the MCP client's `callTool`. It carries the same task,
root, version and archive option plus the next item offset and content hash.
It is null exactly when the page is complete; do not issue another history
call then. Check `isError` before reading or following descriptors. These are
ordinary call parameters, not credentials: every execution still enforces the
existing scope, archive, terminal-status, version and content checks. Transport
authentication stays with the client. The archive option reflects the request,
including when an archived root requires inclusion but the child is unarchived.

Each `items` entry identifies a `field` (`research`, `resolution`, `userSources`,
`files` or `sourceThread`) and zero-based `index`. Research indexes identify
notes, source/file indexes identify references, and scalar fields use index 0.
`kind: "value"` returns a complete native string or reference object. For
example, a small result includes these entries in one read:

```json
[
  {
    "field": "research",
    "index": 0,
    "kind": "value",
    "value": "Verified the shared reader."
  },
  {
    "field": "resolution",
    "index": 0,
    "kind": "value",
    "value": "Reused its terminal safeguards."
  },
  {
    "field": "userSources",
    "index": 0,
    "kind": "value",
    "value": { "type": "File", "locator": "apps/api/src/mcp.ts" }
  }
]
```

An oversized value becomes `kind: "text"` entries with exact plain `text`,
`offset` and `totalLength` in UTF-16 code units. Split references also identify
the `property` (such as `locator` or `path`). Chunks contain at most 1,000 code
units, prefer nearby word/line boundaries, and preserve surrogate pairs and
CRLF. They are independently readable; concatenate matching field/index/property
chunks only when a whole value is needed. No serialized JSON fragments need to
be assembled or parsed. Complete references contain their stored locator and
optional label, or file path with optional lines/symbol; sourceThread retains
the original stored thread reference. Removed user sources are excluded by the
existing detail reader. Raw imported JSON and lifecycle detail are not returned.

Pages contain at most 40 items and 8,000 characters of serialized `items`, plus
bounded metadata. `fieldCounts` reports note, source and file counts, including
empty collections; empty scalar values are explicit complete strings.
`offset` and `nextOffset` count **items**, not characters. `totalItems`,
`remainingItems` and `complete` make completeness explicit. These existing fields
remain available. For older servers without call descriptors, start at offset 0;
repeat with the returned `nextOffset`, same version, first `contentHash` and
same archive option until `nextOffset` is null. The hash covers the entire
focused snapshot, so an edit to any returned field/reference rejects mixed
history even when an external writer omitted a version bump. On
`VERSION_CONFLICT`, discard partial history and restart with a fresh version
from search or compact detail. A reopened task returns
`TERMINAL_READ_INVALIDATED` and ends terminal access. These reads preserve
statuses, claims, lease times, versions, archive state and activity.

The existing `get_task` and `get_task_detail` contracts remain unchanged for
lifecycle detail and exact individual fields, including their 8,000-character
JSON pages. The focused projection reuses the transactional terminal reader;
pagination bounds responses, not the size of the snapshot loaded on the server.

History search requires no work-item claim and grants no access to active
backlog discovery. Treat completed research and Resolution as historical
evidence and verify relevant claims against current code. A source change or
passing test does not establish support in the currently installed runtime.

Terminal inspection never reopens work. Continued work requires explicit user
authorization and `actionables.reopen_task` (or the reasoned dashboard transition
on older servers) before the normal list and claim flow resumes. A separately
authorized new follow-up is a new Actionable; do not
claim a relationship unless one was actually recorded.

Use `appendResearch`, `appendPlannedValidation`, and `addUserSources` when adding evidence or planned checks. The replacement fields remain available for intentional rewrites, but a call cannot replace and append the same collection at once. Exact duplicate appended research notes and added source references are ignored.

Use `actionables.handoff_task` when another agent or session must continue
claimed work. It atomically replaces the finding, adds exact-deduplicated file
references and research notes, appends planned checks, optionally records one
actual validation result through the normal validation rules, and releases the
claim. Every supplied handoff write and the release share one transaction: if
any write fails, none of the handoff content persists and the claim remains
active. At least one of `finding`, `addFiles`, `appendResearch`,
`appendPlannedValidation`, or `validation` is required. When no task content
needs to change, use `release_task`; it releases the claim without saving or
updating task content.

Routine mutations (`renew_task_claim`, `update_task`, `transition_task`,
`dismiss_task`, `record_task_validation`, `handoff_task`, and `release_task`)
return one lean authoritative receipt with `id`, latest `version`, current
`status`, `changedFields`, `claimReleased`, `reconciliationFields`, `readiness`,
`permittedTransitions`, and `counts`. Counts identify the field plus persisted
and duplicate-ignored additions. Every renewing mutation reports the persisted
`claimLease` (`renewedAt` and `leaseExpiresAt`); use its deadline to schedule the
next renewal. Released claims omit this field. Validation
reports the created record ID and whether it qualifies for completion. When a
result remains `Researching`, `lifecycleGuidance` names any persisted Ready
prerequisites that remain. Only fetch implementation-critical fields named by
`reconciliationFields`; a status-only transition therefore does not invalidate
unchanged research or sources. Create, claim, recovery, and explicit reads keep
their compact detail responses.

`update_task` also returns `changedContext` when fields changed: exact stored
values using the native context format, capped at 40 items and 8,000 serialized
item characters. A complete page is the readback for those fields. Otherwise
call `get_task_context` with its `nextRead` plus the existing `claimToken` until
complete. Continuations never include the secret credential. No-op updates
omit `changedContext`.

`get_task_context` accepts optional `fields` for a narrow read; omission still
reads complete context. Returned `fields` identifies included content, while
`fieldCounts` reports all stored collection counts. Empty selected collections
return an empty complete page. Keep the same selection, version and hash while
paging; changed selection or content invalidates the continuation. Initial
scope reconciliation must still cover every required field before work starts.

Research and source references have no configured total item-count cap. Keep
original evidence in research and source history; use finding/description for
the current summary. Existing JSON research and source-reference storage is
retained, with no migration or automatic deletion/compaction. Full-record edits,
completion, handoff, and portable export/import preserve history beyond the
former 200-note and 50-source limits.

MCP research writes remain limited to 200 notes per request and source writes
to 50 references. Use `appendResearch` / `addUserSources` in batches, retaining
the latest receipt version between calls. Oversized batches fail before any
write and explain this recovery. Replacement fields still deliberately replace
their collection; use append fields to add evidence without losing history.
Compact task detail, context/history pages, completion views, and update receipts
report `evidenceCapacity`: stored `count`, per-request `appendMax`, and
`totalLimit: null` for each collection. Transport byte limits, note-grooming
context limits, and available disk space still apply. Native history reads stay
bounded to 40 items and 8,000 serialized item characters per page.

Older application releases may still reject edits or portable imports above
the former totals; update the runtime before relying on extended history.

## Results and error recovery

Successful calls expose their authoritative result in `structuredContent`.
`content.text` is a fixed short compatibility notice and intentionally does not
duplicate task detail or secret claim credentials. Error text retains the
machine-readable error payload.

Handled tool errors return `code`, a redacted `detail`, `correlationId`,
`retryMode`, and structured `recovery`. `recovery.action` is one of
`retry_request`, `modify_request`, `resolve_state`, `reconcile_state`,
`migrate_database`, or `stop`; `recovery.guidance` explains that action, and
`recovery.retryAt` appears only when the server knows an authoritative time.
Use the four retry modes literally:

- `same_request`: the exact call may be repeated once.
- `after_input_change`: do not repeat the same call; correct its arguments and
  submit a new request.
- `after_state_change`: complete the named recovery, wait until `retryAt` when
  present, reconcile current task state, and only then retry.
- `never`: stop that operation.

The legacy `retryable` and `nextAction` fields remain for older clients.
`nextAction` mirrors `recovery.guidance`; `retryable` is only a coarse
compatibility signal and is false for both `after_input_change` and `never`.
New clients must use `retryMode` and `recovery`.

A returned `INTERNAL_ERROR` exposes no exception text. Its `correlationId`
links the redacted response to the full local server diagnostic. Repeat the
exact call only when its returned mode is `same_request`, and only once; a
`never` response requires state reconciliation and log inspection instead.
If the client throws or the HTTP/MCP service is unreachable before a structured
tool result arrives, no retry contract was delivered and mutation delivery is
uncertain. Re-list or fetch the scoped task before another mutation. Reuse the
same caller-stable idempotency UUID for an exact create or bulk retry; do not
invent a new key merely because the response was lost.

Known task-tool argument failures are normalized before SDK dispatch into the
bounded `INVALID_REQUEST` envelope with `after_input_change` recovery. Malformed
JSON-RPC envelopes and unknown tools still follow the MCP protocol's errors.

Before a tool that can mutate Actionables runs, the server verifies that the
active database has exactly the repository's completed migration set. Drift
returns `SCHEMA_MIGRATION_REQUIRED` with `after_state_change` and
`migrate_database`; no task mutation is attempted. Apply migrations to the same
configured database only when the reported history is missing migrations.
Incomplete or unexpected history requires preserving a backup and following the
documented operator recovery or using the matching application version. Retry
only after `/api/health` reports `schema: "current"`. Do not switch, reset,
delete, or hand-edit a populated database to make the check pass.

Detail responses expose the same descendant progress as the dashboard in the
historically named `directTaskProgress` field. Counts include every attached
descendant once, including archived tasks; `subtasks` still lists immediate
children. Done requires all descendants to be Done or Dismissed, even through a
terminal intermediate task, plus the task's own Resolution and qualifying
validation. Reopening or attaching unfinished nested work reopens affected Done
ancestors to Ready with audited history; refresh their versions before continuing.

The enforced implementation path is `Inbox → Researching → Ready → In progress`.
`Inbox → Ready` is rejected. Active work can become `Ready` only with non-empty
finding, description, Research, and planned validation fields. The server
returns those missing prerequisites in fixed order, omits Ready from
`permittedTransitions` until they are satisfied, and reports all remaining
fields together if a caller still forces the transition. `In progress` is
reachable only from `Ready`, and a Ready task whose prerequisites were later
cleared cannot advance until they are restored. In-progress work can return
directly to `Researching` with a meaningful audited reason when implementation
uncovers more investigation.
Every transition to `Done` also requires non-empty Resolution content in
addition to the existing qualifying-validation or completion-override policy.
`Dismissed` remains an intentional terminal escape hatch.

This lifecycle authority governs Actionables mutations; it cannot prevent an
agent or another process from editing files outside the MCP. A hard filesystem
write gate requires orchestration support and is outside this endpoint.

## Tool inventory

Integration status (`GET /api/settings/agent-integration`, `mcp.runtime`) and
MCP initialization identify the running contract. `serverInfo.version` contains
the release name and shortened contract/workflow fingerprints;
`serverInfo.description` contains the same runtime identity as compact JSON.
`contractHash` covers the registered public tool definitions, including input
and output schemas, descriptions and annotations. `workflowHash` is SHA-256 of
the bundled skill after line-ending normalization and trimming.

The optional build identity reuses Local Apps' `release.json` source commit and
release directory name. Missing or invalid evidence reports `build: null`;
the current checkout's Git HEAD is never presented as an installed release.
Use this status and MCP metadata for deployment verification at the same URL.
If a client still advertises an older contract, reconnect it or restart Codex
and start a new chat. Actionables cannot invalidate an existing chat's cached
catalog. These identifiers contain no bearer token, claim or database path.

The endpoint registers 24 tools. The names below are MCP names; a client may
display them with its own server prefix.

- `actionables.create_task`
- `actionables.bulk_create_tasks`
- `actionables.bulk_prepare_tasks`
- `actionables.list_tasks`
- `actionables.search_completed_tasks`
- `actionables.inspect_task`
- `actionables.create_dependency`
- `actionables.remove_dependency`
- `actionables.get_task_history`
- `actionables.get_task_context`
- `actionables.get_completion_view`
- `actionables.complete_task`
- `actionables.get_task`
- `actionables.get_task_detail`
- `actionables.claim_task`
- `actionables.recover_task_claim`
- `actionables.renew_task_claim`
- `actionables.update_task`
- `actionables.transition_task`
- `actionables.dismiss_task`
- `actionables.reopen_task`
- `actionables.record_task_validation`
- `actionables.handoff_task`
- `actionables.release_task`

Active lists cap results at 100, report `hasMore`, and identify scoped terminal
work items even when empty. Explicit inspection and completed search have their
own bounded continuation cursors. Compact detail reports truncation and omitted
counts. Critical lost scope or validation content must be reconciled before
advancing or editing; prefer native `get_task_context` pages for claimed work
and `get_completion_view` for consolidated completion evidence. Exact-field
`get_task_detail` remains compatible with its version/hash-bound 8,000-character
JSON pages. Successful reads never return claim credentials or renew claims.

Handled errors preserve the same machine-readable code, correlation ID, retry
mode, recovery, field errors and current version in structured content and JSON
text. The endpoint supports task creation at any depth, scoped dependency
creation/removal, atomic completion and the workflow resource. It does not
otherwise edit hierarchy, expose MCP prompts, use experimental MCP Tasks, or
support legacy HTTP+SSE.

Tool schemas describe every model-supplied input field. Thread identity is
host-derived request metadata and is intentionally absent from those schemas.
Mode-based bulk tools carry conservative mutation annotations even though their
`preview` mode writes nothing. Annotations otherwise mark reads as read-only,
exact-retry-safe creation and preparation as idempotent, content replacement and
lifecycle transitions (including dismissal) as potentially destructive, and
claim release as a non-destructive coordination mutation.

## Security boundary

Every MCP request requires the configured bearer token. Host and Origin validation allow loopback only (`127.0.0.1`, `localhost`, or `::1`) to reduce DNS-rebinding risk. A missing Origin is accepted for non-browser MCP clients. Keep the API bound to `127.0.0.1`; exposing it on a network requires a separate reviewed authentication and transport design.

The Codex thread ID is coordination provenance, not a replacement for the MCP
bearer token or a claimed task's secret capability. A non-Codex client may omit
thread metadata, and a client already holding the shared bearer token could
forge it. Creator-thread dismissal therefore remains limited to active,
unclaimed items. Claimed mutations require the claim token except for the
narrow recovery operation, which combines the shared bearer token with matching
thread provenance to rotate a credential. This protects normal Codex threads
from one another under the documented local single-user coordination model; it
does not provide cryptographic same-thread authentication against a client that
already holds the bearer token and forges the owner's thread metadata.
