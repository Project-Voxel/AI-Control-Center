# Collaboration Specification

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Repository coordination documentation. Proposed procedures and existing-tool controls require team approval and separate verification.

## Identity and roles
Each developer uses a separate identity; no shared tokens. Proposed roles: Owner (scope and policy approval), Administrator (platform settings), Developer (assigned code/assets), Designer/Artist (assigned content), Tester (verification), Viewer (read only). An AI agent acts on behalf of an authorized human with narrower privileges, never as an independent owner.

## Shared workspace
Maintain project ID, members, task registry, approved context references, change proposals and audit entries. Separate personal conversations, credentials and private local paths from shared context. A developer can grant access only within their own authority. Ownership and ACLs must be enforced at the relevant backend or source-control layer, not just hidden in the UI.

## Task lifecycle
OPEN → ASSIGNED → IN_PROGRESS → REVIEW → VERIFIED → CLOSED; BLOCKED and REJECTED are explicit states. Each task records owner, scope, paths, acceptance criteria, reviewer, baseline ref and evidence. Reassign or release ownership explicitly. Never claim completion merely because an agent produced output.

## Concurrency
Use reviewed branches or equivalent change proposals, source-control locks for non-mergeable files, and conflict detection against baseline versions. Do not silently overwrite a teammate's work. On conflict, stop the affected write, preserve local changes and escalate to the responsible developers.

## Proposed acceptance cases
Two independent identities; denied cross-project access; concurrent task assignment; binary edit collision; rejected review; audit reconstruction; revoked user access; offline reconnection without lost changes. Hosting and identity provider remain open.

## Human-maintained task lifecycle
Use [task and result templates](COORDINATION_CONTRACTS.md) with existing GitHub issues/PRs/Markdown where approved, or restricted records for private work. READY, CANCEL_REQUESTED, UNCERTAIN and CANCELED are manual status refinements. No task engine, API or backend. Verify actual effects before retrying; no shared credentials or private chat synchronization.

## Repository-only scope (v0.3.0)
Human coordination, not an ACC application. Existing platform permissions and independent reviews are required.
