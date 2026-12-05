---
title: Live GitHub Issue Langflow node
status: draft
kind: interface-contract
owners: [laomedo-maintainers]
last_reviewed: 2026-10-13
applies_to: [laomedo]
supersedes: null
related: []
---

# Live GitHub Issue Langflow node

Tracking: specs #374, Laomedo #160. Owner decisions: [0009](../../../decisions/0009-live-github-issue-node.md).

## Controls and selection

The visible node is GitHub Issue. Repository URL accepts an HTTPS github.com
owner/repository root, without credentials/query/fragment or arbitrary API paths.
Labels is a searchable multi-select of actual repository labels. Issue is a
searchable dropdown showing number and title. All selected labels must match.
Open issues are the initial default; an advanced State selector supports open,
closed or all. These state defaults are implementation proposals, not additional
owner interview answers. PRs never appear as issues. Discovery is bounded and
paginated; an incomplete result is a refusal, not an apparently complete empty list.

Changing repository clears labels and issue. Changing labels or state clears
issue. Refresh preserves a still-valid exact issue identity. Unavailable or
changed selection never silently substitutes another issue. Failed, empty and
loading states are visible; a late old response cannot overwrite current controls.
The [editable states](../design/github-issue-node.drawio) are the UI authority.

## Execution and outputs

Without Operation, execution retrieves the current selected issue. It revalidates
repository, issue identity, state and ALL label predicates using fresh data.
Issue Data carries repository/number/URL, current title/body/state/labels/update
marker and fetched-at evidence. Task Message provides readable issue context for
an agent, treating issue text as task data rather than permission to execute it.
An unavailable issue or failed/unknown operation stops the Task branch, so an
error message is not dispatched as an agent prompt. Operation Result remains
routable. The same cached execution result serves all outputs of one node invocation.
No model call is made by this node.

An internal fetched-content hash is evidence, not a permanently frozen picker.
The historical base64 FrozenIssue fixture remains separate. Migrating a live demo
must explicitly adapt its downstream context/task bindings and preserve its budget;
renaming the old fixture alone does not establish a live connection.

## Incoming Operation

An optional Issue Reference input can receive the identity from an earlier node,
so a separate downstream instance can apply an operation without creating a graph
cycle. It must match the configured repository and any explicit picker selection.
It carries identity, not permission or authoritative current issue content.

Operation is optional Data:

```json
{"action":"modify","request_id":"opaque-effect-id","grant_ref":"host-capability-reference",
 "changes":{"title":"Updated title","body":"Updated body","labels":["implementation"]}}
```

Close uses action close and no changes. Repository and issue target come only from
the node's selected identity; incoming target overrides, extra fields and arbitrary
API methods are refused. Modify patches only supplied title/body/labels; labels
replace the complete issue label set, with [] explicitly clearing it. Empty body
is allowed, empty title is refused. Labels must exist in the selected repository.

The opaque grant reference resolves only on the host to an existing run-scoped,
expiring capability. Grants enumerate permitted issue numbers and issue_update
operation; no ambient host login or raw credential enters graph fields or the
agent. Merely connecting Operation does not mint a grant. Expiry, revocation and
connection-generation guards remain authoritative. No write is allowed when the
host cannot resolve the exact capability/target.

The host rechecks grant expiry/revocation immediately before PATCH, after any
preceding reads. It cannot retract a request already sent to GitHub.
The host re-reads the issue and sends an expected content/update marker with the
narrow patch. Transport compares current content before PATCH and verifies
acknowledgement/readback. This is an optimistic check, not GitHub atomic CAS;
a concurrent change after the comparison remains a documented race.

Operation Result distinguishes not_requested, succeeded, failed and unknown.
A durable request/effect identity is recorded before dispatch. Re-evaluating an
output or retrying the same identity returns its prior result; changing payload
under that identity is refused. Timeouts, lost acknowledgements, process death or
inconclusive readback remain unknown and do not trigger another PATCH. A successful
close/label change returns the confirmed updated issue even when it leaves the
original filter; subsequent reads must choose a matching issue again.

## Verification and activation

Credential-free transport and native tests cover AND filtering, pagination,
PR exclusion, stale selection, current reads, close/title/body/labels patches,
foreign/expired/revoked grants, duplicate output evaluation and uncertain delivery.
Browser checks use an imported source-only graph with a fake GitHub transport.
No live issue edits are inferred from this implementation request.
Live activation needs a reviewed connection/configuration draft; actual close/
modify acceptance requires explicitly scoped disposable issue write permission.

## Transport bounds and source references

The implementation scans at most ten 100-row pages with a 60-second discovery
budget; reaching a full last page refuses an incomplete result. Label selection
is bounded to 100 names, each at most 100 characters. Modify title is at most 256
characters, body at most 256 KiB UTF-8. These are application bounds, not claims
about GitHub's maximum supported sizes. The request, response and persisted
request-hash envelope remain bounded to 1 MiB. The backend supports one explicitly
configured repository connection per service instance; no ambient gh login fallback.
Without host grant bindings, writes are unavailable, not silently performed.

Primary API references checked 2026-10-13: [repository labels](https://docs.github.com/en/rest/issues/labels)
and [issue reads/updates](https://docs.github.com/en/rest/issues/issues).
GitHub's issues API also contains PRs, so the transport explicitly excludes them.
The node uses the existing pinned Langflow 1.12.3 MultiselectInput and Data ports.


## Issue viewer tabs

Owner-selected update 2026-10-13, specs #376 / Laomedo #162: the node toolbar
replaces Code with Issue viewer and Open in GitHub. Other nodes retain their
existing controls. Issue viewer opens a read-only panel with current title,
body, labels, state, number and update/fetch markers. It uses the exact configured
repository and issue number, revalidates current filters, and never performs an
operation or model call. Closing or changing selection aborts/ignores old reads.
Empty selection, loading and read refusal have explicit states. Retry repeats
only the read. Issue text is data: raw HTML, scripts and remote images never run
or load. Markdown links require an explicit user click and safe HTTP(S) URLs.

Open in GitHub opens the exact selected issue URL in a separate browser tab with
noopener/noreferrer. It is disabled when the selected identity is absent or
invalid; it never opens an arbitrary URL supplied in issue text. An instance
fed only by a runtime Issue Reference without a configured picker reports that
no inspectable UI selection is available rather than guessing an issue.


## Saved GitHub account connections (#286)

Owner-selected on 2026-11-16 in implementation issue
[laomedo#286](https://github.com/amadou-6e/laomedo/issues/286): both Issue and PR
nodes use saved GitHub accounts for reads and the existing scoped modify/close
operations, including private repositories. The **Saved accounts** page of each
node's Draw.io owns GN286-S01 through GN286-S07 and the approval screen. Earlier
pages retain the explicit configured-host-service path.

The Connection selector precedes Repository URL. It lists only connections owned
by the active local profile, with their verified account names and availability.
Selecting a different connection clears discovered labels and Issue/PR choices.
An explicit Configured host connection option retains the existing operator-owned
service path, shown disabled with "Not configured" when unavailable. A saved
connection owned by another profile appears only as "Connection unavailable",
without its account name. An empty selection asks the user to choose a connection.
At execution, an empty connection retains the existing configured-host or public
read path; it is not a saved-account selection. A selected saved account never
falls back to that host service, the public path or another account.

Before discovery and execution, revalidate the current profile/browser lease,
connection generation, numeric repository identity, exact consented repository name
and live GitHub access. Account possession or a repository URL alone is not consent.
Disconnect, expired admission, a stale generation, missing provider permissions or
an unconfirmed rename/transfer refuses new reads and effects. Recovery selects or
reconnects that same account; an ambiguous GitHub 404 never proves a private
repository exists. Tokens stay in host custody, outside graph parameters, browser
storage, exports and Agent workspaces.

### Run admission, history and writes

For saved-account runs, the owner selected **trusted catalog nodes only**.
Before component construction or execution, the host verifies every node,
including unreachable nodes, and its canonical catalog identity and executable code against the trusted host
catalog. A matching display name, posted type or browser-supplied hash is not
proof of trust. Custom nodes and edited Python are rejected, including inside
nested graphs. Repeat validation on the effective graph after native expansion
and tweaks, before its first vertex executes. An unavailable catalog fails closed.
Refuse nodes that load additional saved flows at runtime until that loading path
enforces the same validation before construction. Pin the trusted catalog snapshot
for admission and construction; do not accept a hot-reloaded replacement midway.
Catalog nodes that execute supplied Python in the host backend cannot bypass
this restriction through an input field. Connected Agent tools that are graph
components are subject to the same checks. This does not restrict a trusted Agent
node's normal provider-isolated workspace execution. The restriction applies to
saved-account execution; it does not change the configured-host-service path.

The owner selected a separate credential broker process. The graph process must
not own the vault, reusable GitHub credentials, browser admission signing secrets
or unrestricted broker authority. Broker operations carry only run-, vertex-,
repository-, target- and operation-scoped requests, with the broker independently
enforcing admission, current access and durable effect authority. A copied graph
or job identifier is not authentication. Custom Python elsewhere must not obtain
another run's broker authority. A second process with an unrestricted shared
credential or vault-access path is insufficient isolation. Activation remains
blocked until these boundaries are implemented and verified.
A graph runtime with the same OS identity and access to the vault or broker state
does not satisfy this boundary. Use a container without those resources or a
separate OS identity with enforced access controls. Saved-account runs execute in
a runtime not shared with other runs or profiles; a job capability is never
visible to co-resident graph code. The broker enforces the approved bounds
independently of graph validation and of graph or job data supplied by the worker.
Profile identity records, password verification and signing authority remain in
broker-only storage. The graph runtime cannot write that database or supply
authoritative user records or JWTs to the broker. Its operational graph database
is separate from the broker's identity and credential state.

Owner clarification on 2026-11-30: flow definitions and run history use a
physically separate database from profile identities, password verification and
signing state, even when only trusted broker code writes those operational
records. An untrusted graph runtime receives access to neither broker database.
Operational ownership uses the broker-verified profile identity; operational
records cannot establish authentication or mint authority. Existing history is
not silently deleted, reassigned or copied into the identity store during setup.

The user selected normal local-profile run history, including private Issue/PR text.
Disconnect stops future GitHub access but does not erase history already acquired
by that profile. Native flow, job, trace, build-history and message reads must be
restricted to that owning profile. Exported flow definitions must omit private
runtime output. A public/shared execution route cannot acquire a profile's GitHub
access. Downstream Agents may receive the authorized Issue/PR text, never its
credential or reusable browser admission.

Owner-selected mixed-connection behavior on 2026-11-30: private content acquired
through a saved account may flow to a configured-host Issue/PR write, directly
or through an Agent. The user is responsible for the configured destination.
The host write still requires its existing operator-owned mediation grant and
exact-target/effect controls; saved-account run approval never creates or
broadens host authority. Do not add a separate mixed-graph refusal or expand the
saved-account approval to cover host writes. A failed saved-account operation
must never switch to the host path, or vice versa.

The host binds each private graph run to its initiating profile/lease, exact graph,
job, vertex, selected connection generation and repository. That binding remains
host-only and expires; a serialized graph, restart or copied job identifier cannot
reconstruct it. Native background execution, event delivery and cached results
must enforce this binding, not merely the browser's dropdown request. Logout or
lease expiry stops the next provider read/write. A write already dispatched keeps
its confirmed, failed or unknown outcome; losing admission never triggers a retry.
Previously acquired history remains owner-scoped rather than requiring a live
GitHub connection to read it.

A successful routine credential renewal may continue an already admitted run
only through host-proven refresh continuity for the same account and unchanged
repository consent. Matching metadata alone is insufficient. Reconnect, consent
change, revocation and an uncertain refresh break that continuity. Neither a
restart nor a serialized graph restores it. Buffered browser reads retain their
exact-generation response-release fence.

Every new browser admission still requires a current upstream JWT and live
private lease. Once admitted, a host-only job scope rechecks the initiating lease
and the same active ordinary profile through upstream user lookup; routine
access-JWT rotation alone does not cancel that job. Ordinary lease renewal keeps
the same cookie/digest; it does not switch to a new login lease. Logout, lease expiry,
profile removal or deactivation stops its next private request. This job scope
cannot authorize new browser requests or restore a job after broker restart.

Canvas Run, node Run and playground execution share the same host admission.
If any reachable Issue/PR node has a connected operation input or an Agent feedback
edge, or a configured static operation request, show one combined approval dialog
for the run, listing every saved account,
repository, exact permitted Issue/PR target and permitted modify/close operation
kind. This is an upper bound, not a preview of Agent-generated patch content.
Current picker targets are mandatory for write-capable saved-account nodes;
no target means "Choose an Issue/PR before allowing changes", with no job dispatch.
Runtime references must match those approved targets. Downstream references cannot
expand them. Runtime operations outside the envelope fail before dispatch with
`github_node_operation_not_approved` and a failed outcome, never unknown.

A run with no reachable connected/static operation request or feedback edge is read-only
and bypasses approval. It receives no mediation write grants. An unexpected write
attempt still fails before dispatch with the same named error. Connecting an
account or pressing a read-only Refresh grants no writes. Several Issue/PR nodes
share one combined dialog; the user approves once rather than once per node.
Cancel dispatches no job or change.

Saved-account Issue/PR nodes execute as ordinary graph components. They do not
offer an Agent tool-mode interface; Tool Mode is refused during preparation.
Earlier PR operation outcomes remain evidence, never static requests to replay.

The plan is consumed once when starting the exact graph job. Within that run it
covers all permitted effects on the listed targets, not just the first effect.
Changing connection, repository, target or executable graph requires a new plan.
Each effect still uses the existing mediated exact-target grant, optimistic content
verification, connection-generation fence and durable request identity. Repeated
evaluation of the same effect cannot dispatch twice. Unknown delivery is not
silently replayed; a new run requires new approval and cannot erase an existing
unknown effect record. Approval cannot authorize arbitrary endpoints, PR merge
or issue creation.

Host-owned saved-account PR feedback reservations remain valid until the approved
run's deadline, including when an Agent takes longer than five minutes. Applying
the proposal still requires the initiating live login, current repository access
and a valid scoped grant; renewal cannot extend the run deadline or revive revoked
authority. The configured-host feedback path retains its existing five-minute
reservation limit.

New account-owned private Apps request Issues and Pull requests write, alongside
Contents/Metadata read. Existing Apps need their own GitHub settings and installation
approval updated before using additional permissions. Never replace an App
automatically, borrow another account's App or claim permissions before GitHub
confirms them. Missing permissions still refuse the operation. GitHub permission
is only an upper bound; it never replaces the narrower per-run approval.

Owner deferral on 2026-12-01: the new connection-settings and permission-upgrade
interface is deferred from #286. Future graph settings belong in a **Settings tab
in the graph's left column**, preserving the graph context. This placement does
not change profile-owned connection or credential custody. The editable S07
settings screens and outcome states are retained as future proposals; neither a
dialog nor full-page Settings navigation is selected for current implementation.

When that interface is picked up, it must retain the selected connection and
repository, show the required Issues/PR permissions, and offer "Open App settings"
and an explicit online "Check access". The user updates and approves the same
private App's permissions on GitHub; the check creates no write authority. Return
to the graph preserves its selection without starting a run. These deferred UI
controls are not completion criteria for #286; current permission enforcement,
once-per-run approval and private read/write acceptance remain required.

### Maintained isolated launch

The maintained `laomedo-app` command offers explicit `--private-connections`
startup for the trusted catalog broker and isolated graph worker. Preserve the
existing runner-config launch mode for deployments without saved connections;
never load saved credentials into that unrestricted graph application or fall
back to it after an isolated startup failure. These are operator CLI controls,
not additional browser screens or sign-in steps.

Isolated startup requires the compiled `--frontend`, trusted `--components`,
private `--state`, exact loopback `--port`, immutable `--worker-image` digest and
the existing independently supervised `--worker-lease-state`. Optional
`--provider-source` selects an admitted clean source export; `--activity-db`
retains an explicitly selected history file. A runner config cannot silently
configure this mode. Startup itself submits no Agent task or graph run and
creates no write grant. It does not install or replace an OS supervisor.

Initialize ownership markers only for an explicitly selected empty state root.
An existing installation must have recognized markers matching its origin and
port. Preserve its profiles, hashes, signing keys, vault bindings and identifiers.
Refuse unknown populated state, links/reparse points, public/private overlap and
an occupied port; never search for another port, reset identity or reinterpret a
legacy database as a fresh installation. Existing co-located flow/history rows
require a separately prepared preservation/cutover procedure before startup.
Normal startup neither moves nor discards them.

Launch the broker in a fresh process with an explicit filtered environment before
native settings or credential services load. Keep OS/runtime essentials and
explicitly selected local host-service URLs and token-file paths; omit ambient
provider credentials, API keys, proxy settings, arbitrary native auth overrides
and workspace dotenv loading. Token contents are never command arguments or
serialized launch settings. Effective native settings must still enforce local
profile admission and the separate identity/operational database paths. The
broker alone can open identity and credential stores; graph workers retain the
existing network, mount, process and credential restrictions.

Verify fresh initialization and recognized restart using actual native services,
stable-origin browser login, separate physical database contents, worker lease
readiness and refusal of unsafe state/configuration. Exercise the maintained
command, not a verification launcher. Synthetic credentials and model replies
support transport checks but do not replace the live acceptance below.

### Offline preservation of an existing installation

Owner scope approval on 2026-12-01 includes development and testing of a limited
offline preservation command for existing profiles and co-located flow history.
It does not authorize applying the command to personal data or stopping a running
installation. The later apply decision uses a concrete report of exact paths,
processes, backup location, verified counts and expected interruption.

The command is separate from startup, HTTP APIs, graph nodes, Agents and MCP tools.
Its inspect, prepare, apply and reconcile phases retain the same state root,
origin/port, profile IDs, signing key and credential references. No vault secrets
are read, copied, decrypted, rotated or exported. Provider directories, volume
bindings and an existing separate activity store retain their locations.
Byte-exact copies of the database in the owner-only maintenance backup and
identity stage remain permitted under the same custody rules. This does not
permit opening the vault, decrypting secrets or extracting credential values.

The owner's 2026-12-05 decision preserves recognized existing API keys and
provider settings unchanged in the protected identity/credentials database;
their presence alone is not a reason to refuse preservation. Classification must
be explicit and bound to the recognized native schema and field ownership,
not inferred from a table name or a nonzero row count. Only fields named in the
reviewed, schema-bound classification count as known. Preserve exact stored
values and credential references without decryption, rotation or export, and
never place them in the operational database, worker inputs or reports.
Unknown or unclassified secret-bearing data still blocks preservation,
including configuration embedded in operational flow records. This decision
does not waive the project-authentication or incoming-reference refusals below,
or authorize access to personal credentials or a personal migration.

Admit only recognized current schema and ownership. Refuse ambiguous paths,
corruption, required journal recovery, populated project authentication settings,
unclassified secret-bearing configuration, and populated tables with incoming
references to the operational tables. Re-inventory dependencies under the pinned
native version; never silently delete, cascade or reclassify those records. Such
data remains preserved and needs a separately selected handling scope.

Preparation requires a cold installation, its existing ownership locks and proven
OS-level writer exclusion throughout snapshot, staging and publication. Confirm
the exact old launcher cannot reopen the root; unknown shutdown or active work
blocks. On Windows, prove writer/mapping exclusion, existing and newly created
WAL/shared-memory sidecars, and same-file in-place identity rewriting using
disposable data before enabling apply. The owner's 2026-12-05 design decision
allows rewriting the identity database while preserving its filename and file
identity, with verified backup and operator-reviewed recovery under the rules
below; it does not authorize applying the command to personal data. If the
combined exclusion cannot be proved, do not build an enabled apply path.
A successful write or flush alone proves neither
two-store atomicity nor power-failure durability.

Keep a verified consistent full SQLite backup and private staging under an
owner-only `<state>/maintenance/<operation-id>/` directory outside public and
Agent mounts. Check capacity and access controls before preparing it. Every
original row remains in the backup; there is no automatic deletion. Produce
complete identity and operational stages using the existing canonical schema,
preserving exact IDs and values. Check table contents, foreign keys and integrity;
never coerce history through replacement domain models.

A typed durable maintenance journal and early launcher refusal for pending or
unknown maintenance must be implemented and independently reviewed before apply
code exists. All destination SQLite sidecars, including WAL, shared-memory and
rollback-journal files, are covered by custody and reconciliation. Existing
sidecars are archived under exclusion before publication; stale sidecars never
remain beside a published store. Fresh
zero-byte guards at the identity sidecar names are permitted only with proven
creation, custody and release semantics; their presence alone does not establish
writer or mapping exclusion. Publish the verified operations stage before
rewriting the identity database from its verified stage, preserving the admitted
identity file's name and file identity. The journal and reconciliation must
use the actual selected rewrite method and its failure model, proven with
disposable data; this contract does not select raw copying or SQLite-mediated
rewriting. They must distinguish original, complete new, partial and unrecognized identity contents;
an interrupted rewrite remains stopped rather than being treated as published.
Hold the refusal gate through final paired verification, and test interruptions
at every publication boundary. Reconcile only exact manifest/artifact identities.
Changed destinations remain stopped with their artifacts intact; never replay row
deletes, merge unexpected stores or restore a backup over newer data automatically.
Inspection and reports expose safe phase codes, table names and aggregate counts,
not profile names, hashes, messages, credentials or private row contents.


### Acceptance for saved accounts

Use the real authenticated UI and an owner-approved disposable private repository:
select each account, discover actual issues/PRs, view details, run reads, approve a
bounded reversible modify/close operation and verify its acknowledgement/readback.
Verify account/repository mismatch, missing permissions, cancelled approval,
expired/revoked admission, generation rotation, stale choices, repeated evaluation,
unknown delivery, owner-scoped history/cache/events and output-free exports.
Credential-free tests support these controls but are not live acceptance. A source
or layout review does not establish that native graph execution is integrated.

Verify the separate operational and identity database files and their contents:
flow definitions and run-history rows belong only to the operational database;
profile authentication material belongs only to the identity/custody stores.
Exercise a mixed saved-account-read/configured-host-write graph using separately
authorized host authority, and refuse missing or mismatched host grants without
replaying effects or treating saved-account approval as host permission.
