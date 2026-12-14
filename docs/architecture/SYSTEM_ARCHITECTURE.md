# AI Control Center — System Architecture

**Revision:** 1.0-draft | **Date:** 2026-12-14 | **Concept:** v0.2.3 | **State:** DESIGNED / approval OPEN / NOT IMPLEMENTED / NOT TESTED

Design only. No configuration, code, infrastructure, provider connection or security setting changes authorized. Gemini excluded. Starting checkpoint: 0630bd8d863c1b25d58434780b00c46d446b77c878a6d6b9137cf6d66fe4d2fb.

## Purpose and architectural drivers
Coordinate existing ChatGPT Desktop, Codex and Claude clients for a multi-developer Unreal Engine 5+ project. Retain the native tools and their account boundaries. Blender and multi-PC SSD workspaces remain provisional; no game genre, engine minor version, provider, hosting, storage or programming stack selected. Requirements R-01–15 remain unchanged; see [traceability](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md). This is a target design, not an installed system.

## Context and containers
```mermaid
flowchart TD
 H[Human developer] --> UI[ACC project dashboard]
 UI --> CO[Coordination and policy]
 CO --> DB[Private shared task and evidence store - option]
 CO --> HA[Human handoff]
 CO --> LA[Approved local execution adapter - optional]
 HA --> D[ChatGPT Desktop / Claude interactive]
 LA --> C[Codex SDK or Claude Agent SDK - candidates]
 D --> E[Local editor tools within authorized scope]
 C --> E
 E --> U[Unreal MCP - experimental]
 E -. gated .-> B[Blender MCP - HOLD]
 E --> W[Local SSD workspace]
 W --> V[Selected version and asset store - OPEN]
 DB --> G[Reviewed public documentation only]
```
Replicate the local execution lane per PC. The logical coordinator may initially be manual records rather than a deployed service. A private shared store is a candidate, not approved infrastructure. No network path to a raw editor endpoint from another PC.

## Components and ownership
| ID | Component | Primary responsibility | Boundary / dependency |
|---|---|---|---|
| AC-01 | Project dashboard | Tasks, approvals, progress, evidence, client availability | No token storage or unrestricted shell |
| AC-02 | Project/context registry | Versioned approved project facts, requirements, context bundles | No automatic chat-history copying; private/public classification |
| AC-03 | Identity and policy | Actor, roles, project/device scope, approval decisions | Enforce at trusted service and local execution boundary |
| AC-04 | Task coordinator | State machine, dependencies, assignment, cancellation | Not a general agent/model engine |
| AC-05 | Capability registry/router | Client, mode, version, supported operations and route status | Deny unknown backend or Gemini; never assume client parity |
| AC-06 | Handoff and execution adapters | Manual transfer or supported SDK-owned session | No GUI scraping, hidden account reuse or arbitrary existing conversation takeover |
| AC-07 | Local workspace guardian | Root mapping, instance identity, authorized operation scope, local preflight | Not a new privileged daemon by default; implementation choice OPEN |
| AC-08 | Editor integration boundary | Existing Unreal MCP/Assistant, later qualified Blender MCP | Editor-side enforcement and OS isolation required |
| AC-09 | Asset/version coordination | Asset IDs, ownership/locks, manifests, transfer requests | Actual binary store and lock authority OPEN |
| AC-10 | Evidence/review | Record outcomes, provenance, independent reviewer and state diffs | Cannot mark PASS from agent completion alone |
| AC-11 | Observability/recovery | Health, stale/unknown state, cancellation and reconciliation | Avoid confidential prompts, paths or keys in public logs |
| AC-12 | Repository adapter | Reviewed documentation/code change proposal and ref checks | No autonomous merge or bypass; branch protection separate approval |

The components are logical responsibilities, not 12 services. Prefer a modular monolith or manual-first coordinator; avoid distributed complexity until justified. AC-03/07/08 controls must actually constrain the executing process, not merely display policy.

## Deployment alternatives
A: manual-first shared task records + individual existing clients, no new service. B: local application per PC plus approved private shared coordination service (recommended target candidate after identity/storage decisions). C: central execution host/cloud: defer, would increase remote access, security and asset-transfer complexity. For MVP prefer A, then test B; user has not selected a hosting model. No website required. Windows is an initial environment to investigate, not an exclusive platform mandate. WSL/VM/host distinct trust and network boundaries.

## Data ownership and consistency
Private shared metadata: project/task IDs, requirement refs, approval decisions, ownership, result/evidence references. Local data: actual drive mappings, tokens, editor instances, transient context and working files. Authoritative asset revisions live in the approved version/asset store; do not make a local replica authoritative alone. Public GitHub only reviewed non-sensitive documentation or explicitly approved code. Private collaboration data must not be stored here. See [storage policy](../policies/STORAGE_POLICY.md) and [sync specification](../specifications/SYNCHRONIZATION_SPEC.md). Central state must use revisions/compare-and-set and event IDs; offline drafts may be captured but no new shared write lease while authority is unreachable. Reconcile on reconnect. No replication of model private history or secrets.

## Failure and quality
Fail closed on unknown provider, stale approval, version drift, missing lock, unverified editor instance, lost coordinator or ambiguous mutation. Cancel stops further dispatch but is not proof of rollback. Reconcile actual side effects and restore via approved mechanisms before reassigning. Define latency, cost, disk, RPO/RTO and retention budgets before qualification. No numerical target is invented. See [contracts](../specifications/COORDINATION_CONTRACTS.md), [client strategy](CLIENT_COORDINATION_ARCHITECTURE.md), [trust boundaries](DEPLOYMENT_SECURITY_ARCHITECTURE.md) and [validation](../testing/ARCHITECTURE_VALIDATION_PLAN.md).
