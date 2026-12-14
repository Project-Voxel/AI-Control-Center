# Coordination Contracts and State Model

**Revision:** 1.0-draft | **Date:** 2026-12-14 | **Concept:** v0.2.3 | **State:** DESIGNED / approval OPEN / NOT IMPLEMENTED / NOT TESTED

Design only. No configuration, code, infrastructure, provider connection or security setting changes authorized. Gemini excluded. Starting checkpoint: 0630bd8d863c1b25d58434780b00c46d446b77c878a6d6b9137cf6d66fe4d2fb.

## Contract principles
Logical versioned contracts, not executable schemas or APIs. Use opaque IDs; UTC timestamps; project-scoped authorization; compare-and-set state revisions; stable correlation and idempotency IDs. Unknown major schema versions rejected; optional fields forward-compatible only after validation. No raw secrets, private machine paths, full personal chat history or unrestricted commands in shared metadata.

| Record | Required logical fields | Authority |
|---|---|---|
| Project | project ID, approved requirement baseline, owner role, classification, workspace policy | Human project owner |
| Device/workspace | device ID, owner, project ID, version, health, local root reference | Local developer; actual path local only |
| Capability | client/provider/model identity, mode/executor, version, operations, effects, supported transport, trust boundary, availability timestamp | Registry; verified by local adapter |
| Task | task ID, project, revision, owner, requirement refs, intent, allowed resources/effects, baseline, dependencies, evidence criteria, budget | Coordinator + authorized human |
| Context bundle | bundle ID/revision, approved references, classification, allowed recipient, redaction/expiry | Context owner and reviewer |
| Approval | approval ID, actor, task revision, target device/instance, operation+argument scope, asset/version, expiry, policy version | Independent eligible human when required |
| Lease | asset/workspace ID, authoritative revision, owner, lease token, expiry, fencing/version | Selected authoritative lock store; OPEN |
| Execution | execution ID, task/approval/lease refs, client/provider, session ref, status, timestamps, idempotency key | Approved local adapter or human handoff |
| Result | execution ID, outcome, proposed changes, changed artifact refs, checks, uncertainty, costs if available, evidence refs | Executor; not acceptance authority |
| Evidence | case ID, baseline, expected/actual, sanitized artifact/hash where available, reviewer, result | Independent reviewer |
| Event | event ID, revision, actor, type, correlation, timestamp, sanitized details | Append-only logical history; actual storage OPEN |

## Task lifecycle
```mermaid
stateDiagram-v2
 [*] --> OPEN
 OPEN --> ASSIGNED
 ASSIGNED --> READY
 READY --> IN_PROGRESS: valid scope and approval
 IN_PROGRESS --> REVIEW: result returned
 IN_PROGRESS --> UNCERTAIN: timeout or lost executor
 IN_PROGRESS --> BLOCKED: known failure
 UNCERTAIN --> REVIEW: reconcile actual state
 UNCERTAIN --> BLOCKED: unresolved
 REVIEW --> VERIFIED: human acceptance evidence
 REVIEW --> REJECTED
 VERIFIED --> CLOSED
 BLOCKED --> ASSIGNED: reviewed recovery and new scope
 REJECTED --> ASSIGNED: revised task
 OPEN --> CANCELED
 ASSIGNED --> CANCELED
 READY --> CANCELED
 IN_PROGRESS --> CANCEL_REQUESTED
 CANCEL_REQUESTED --> UNCERTAIN: effects unknown
 CANCEL_REQUESTED --> CANCELED: no further effects confirmed
```
READY/CANCEL_REQUESTED/UNCERTAIN/CANCELED are proposed refinements of existing collaboration lifecycle; retain OPEN, ASSIGNED, IN_PROGRESS, REVIEW, VERIFIED, CLOSED, BLOCKED, REJECTED. Cancellation is not rollback. Failure status of a case separate from task state and requirement acceptance. State transitions require actor scope, revision and prerequisites; no direct IN_PROGRESS to CLOSED. Reopening requires new revision and review, not erasing evidence.

## Logical operations
Register/refresh capability; create/assign task; build context; request/decide/revoke approval; acquire/renew/release authorized lock; prepare handoff; report event/result; cancel; reconcile; review evidence; close. Each operation has authenticated actor, project, expected revision, correlation and denial reason. No implementation transport specified. Human handoff must be able to populate same records without claiming automated enforcement; external client action is out-of-band until verified. A coordinator cannot enforce a client's internal tools by metadata alone. Reject automation if effective enforcement not available.

## Concurrency and recovery
Deduplicate event IDs. Use expected revision checks and authoritative lock service with fencing where supported; if storage cannot enforce fencing, require exclusive human ownership and reviewed publish, not a fictional enforced lock. Expired or revoked approval/lease blocks new operations; in-flight effects require reconciliation. On coordinator outage allow private drafts only, not new shared writes. On crash preserve before/after state and manifest; no retry of uncertain mutation. Status UNKNOWN distinct from failed/healthy. Independent backup of metadata and source assets, retention and restore objectives OPEN. No public raw output. See [security architecture](../architecture/DEPLOYMENT_SECURITY_ARCHITECTURE.md), [collaboration](COLLABORATION_SPEC.md), [synchronization](SYNCHRONIZATION_SPEC.md).
