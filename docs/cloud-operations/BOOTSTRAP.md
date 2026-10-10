# Private-cloud bootstrap sequence

Prepared by CommandLine on 10 October 2026 UTC. Proposed next steps, not deployment instructions or new authority. Read the [dated baseline](../../context/cloud-operations/2026-10-10-baseline.md) before using this checklist.

## Target

Use the existing private GitHub hub for coordination, an identified specialist repository for source, one isolated execution host for a single approved task, and approved private storage for receipts/artifacts. Keep public website delivery and private operations separate. A container experiment is not evidence of a persistent server.

Prefer deterministic checks, hashes, parsers, and SQL for exact operations. Refer to the existing [model-routing table](https://drive.google.com/file/d/1XT82cmXfzJjenBBhtYB_G-YTpI7hRLUA/view?usp=drivesdk) only when a task actually benefits from inference. No model route or private-data transfer is enabled by this plan.

## Preparation sequence

| Step | Work to prepare | Acceptance evidence | Stop condition |
|---|---|---|---|
| 1. Select source ownership | Identify the appropriate specialist repository for shared-workspace, Sandbox, and bootstrap source; inspect its README/AGENTS and active branch before proposing an import | Exact repository, visibility, full base SHA, narrow paths, owner, source manifest, and review branch | Destination or scope is unclear; do not put implementation code in this hub |
| 2. Inventory an execution host | Gather OS, CPU/RAM, storage/free space, container capability, current duties, power/restart behavior, and network constraints through an authorized environment | Dated machine-specific report with unknowns, avoiding serials/credentials and unnecessary personal information | No suitable connected host or no authority to inspect it; do not infer that this preparation workspace is the user's server |
| 3. Define one bounded job | Choose an immutable repository revision and restart-safe synthetic fixture; specify input/output contract and resource/timeout limits | Fixed task definition, expected result, hashes, failure cases, and data-destination matrix | Arbitrary shell input, ambient credentials, unrestricted egress, or unapproved private input |
| 4. Prepare recovery | Assemble a local-only metadata/object manifest and test restore to a new isolated directory | Verified source and restored hashes, database/artifact associations, elapsed time, no overwrite/delete, declared coverage | Missing bytes, inconsistent snapshot, altered source, or an unapproved backup destination |
| 5. Reconcile cloud boundaries | Re-read allowed settings; draft exact website/private hostname separation and identity/binding map | Exact ingress list, least-privilege roles, deny tests, preserved MCP/NCP and mail baseline, rollback plan | Existing wildcard overlap, unverified access enforcement, or canceled/denied read |
| 6. Assemble activation package | Consolidate the concrete changes that still need approval | Exact account/host/resources, identities, data recipients, task/duration, one-time and recurring cost limits, rollback and success tests | Any material field or applicable authorization is missing |

Local preparation can continue without provisioning a service. Keep tested implementation artifacts outside this Markdown-only hub until source ownership is settled. A local backup/restore test proves only the selected fixture or snapshot and does not establish an independent production backup.

## Activation gates

Before execution, obtain any required approval for the actual action, not merely this document:

- Host installation/autostart and security-sensitive network changes: identify exact host, software, service, ports, and maintenance/rollback scope.
- New persistent credentials, Access policies, tunnel grants, or expanded permissions: action-time approval and secure credential handling. Never place secret values in source, manifests, receipts, or this hub.
- Cloud deployment: exact private Worker/D1/R2 names, data, users/runner identities, costs, and rollback. Reuse of an existing account is not a spending allowance.
- Scheduled or always-on work: explicit recurrence, stop condition, maximum permitted work, and cost scope. The existing Sandbox trigger remains on its separate approval hold; do not reset its one-start ledger or create a replacement namespace.
- Transfers: only specifically approved content and destinations. Preserve canceled/held R2 migration items; do not count attempted copies as verified.
- Publication: specialist working branch and draft PR within the approved scope; no implied merge, release, public publication, or instructions to another agent.

## Proof before calling it operational

1. Missing/forged/expired/wrong-project identity is denied through every ingress, including preview or workers.dev paths where present. Verify JWT signature, issuer, audience, time bounds, and server-controlled role mapping.
2. Public website code has no private artifact/job bindings and cannot mutate private state. Exact hostnames behave as intended; MCP/NCP and mail configuration remain intact.
3. A single reviewed immutable job executes in an isolated environment with enforced CPU/RAM/disk/time/egress limits, no ambient secrets, and a fail-closed termination boundary. Capture source/toolchain identities and result hashes.
4. Race, retry, restart, and stale-runner tests cannot replace an accepted result or repeat prohibited side effects. Count every paid attempt.
5. Restore a coherent selected metadata/artifact snapshot to an isolated target. Record RPO/RTO, missing items, encryption/key-custody arrangement, and an independent recovery copy the runner cannot erase.
6. Verify idle cleanup, failure behavior, monitoring destination, maintenance ownership, and measured spend. Keep unknowns explicit; one successful smoke test is not an availability commitment.

After approved execution, create a new dated evidence record that names actual checks and immutable implementation commits. Do not retroactively turn this preparation document into a success report.
