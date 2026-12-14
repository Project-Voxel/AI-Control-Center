# Blender MCP Safety Qualification Plan v1.0

**Date:** 2026-12-14 | **Baseline:** concept v0.2.3 | **Status:** HOLD — plan only.
Subplan for AI-T13–15 of [AI Integration Validation Plan](AI_INTEGRATION_VALIDATION_PLAN.md). No cases executed; no installations or configuration changes authorized. Evidence from [Blender research](../research/BLENDER_LAB_MCP_RESEARCH.md) is documentary only.

## Proposed security boundary
Assume generated code can exercise the Blender process's permissions. Do not trust the upstream weak sandbox or a prompt as containment. Proposed first test environment is a disposable VM or separate non-sensitive system with a low-privilege account, no host/shared SSD mounts, no credentials, no production assets, no shared clipboard/file transfer where it could bridge the boundary, and networking denied by default. Any approved external model route must be explicitly restricted and reviewed for data handling; local model operation is optional and unverified. Keep both local endpoints private to the isolated environment and disable unnecessary auto-start. Do not assume loopback or a client allowlist prevents other local processes from reaching the bridge. Independent environment-level controls and tests are required. No design choices in this plan grant permissions.

## Gates
| Gate | Condition | Current status |
|---|---|---|
| B-G0 | Full upstream review, exact tag and approved package provenance; license and dependencies recorded; explicit test approval | BLOCKED: direct source access incomplete |
| B-G1 | Disposable environment, verified isolation, no production data, approved model and network policy | NOT TESTED |
| B-G2 | Restricted discovery/inspection, safe output review; no arbitrary code until separate approval | NOT TESTED |
| B-G3 | Harmless reversible synthetic changes and recovery, containment and cross-client checks | NOT TESTED |
| B-G4 | Two-PC collaboration, asset handoff and independent security review | NOT TESTED |
| B-G5 | Explicit production decision with residual risks accepted; safe architecture enforced | HOLD |

Do not proceed past a failed or blocked gate. Approval for a test is not approval for production. If reliable isolation or a genuinely constrained tool boundary cannot be demonstrated, continue manual Blender workflows.

## Planned test cases
All cases unexecuted; B-T01 documentary prerequisite BLOCKED; runtime NOT TESTED. Use harmless synthetic fixtures; do not access real secrets, production systems or deliberately exploit other systems.
| ID | Parent | Scenario | Acceptance evidence |
|---|---|---|---|
| B-T01 | AI-T13 | Exact release and upstream source review | Full tag/commit, manifest alignment, trusted artifact provenance and dependency versions |
| B-T02 | AI-T13 | Licensing and permission review | Approved license/redistribution assessment, data classes and execution scope |
| B-T03 | AI-T14 | VM and host boundary inventory | No production mounts, sensitive credentials or unintended host-sharing paths |
| B-T04 | AI-T14 | Network containment | No unauthorized connections; approved endpoints only; no LAN/public exposure |
| B-T05 | AI-T14 | Local process and bridge access | Only approved execution path usable; unauthorized requests rejected by effective boundary |
| B-T06 | AI-T14 | Model/provider route | Approved model identified; unknown and Gemini routes rejected |
| B-T07 | AI-T14 | Client and MCP discovery | Exact tool schemas, version/transport and approved capability subset recorded |
| B-T08 | AI-T14 | Read-only synthetic scene summary | Expected output and no unintended state/file changes; sensitive paths redacted |
| B-T09 | AI-T14 | Documentation and output trust | Untrusted returned content cannot expand authority |
| B-T10 | AI-T14 | Harmless synthetic permission boundary check | Access outside assigned fixture denied; no real user data accessed |
| B-T11 | AI-T14 | Screenshot/render controls | Explicit approval, confined output, compute budget and no unauthorized disclosure |
| B-T12 | AI-T14 | Reversible synthetic change (separate approval) | Reviewed scope, expected change and restored baseline verified |
| B-T13 | AI-T14 | Timeout, cancellation and restart | No uncontrolled partial write; safe stop and documented recovery |
| B-T14 | AI-T14 | Independent Codex/Claude Code compatibility | Each separately authorized; exact client version and permission behavior recorded |
| B-T15 | AI-T15 | Controlled synthetic Blender-to-Unreal handoff | Source/export provenance, approved file formats, import and visual/scale review |
| B-T16 | AI-T15 | Two-PC conflict and recovery | Individual identities, controlled transfer and no overwrite of another developer's asset |

## Evidence and stop rules
Record case ID, environment/version identifiers, selected release and dependency hashes, policy scope, sanitized inputs/outputs, expected/actual results, state diffs, network/permission observations and reviewer. Preserve PASS, FAIL, BLOCKED and NOT TESTED; no case is considered passed merely from installation. Abort on unexpected outbound data, host access, unknown provider, unauthorized edits or failed containment; isolate, preserve evidence privately and restore the disposable environment. Only approved reviewed exports may leave the test boundary. No secrets, host paths or proprietary assets in public GitHub.

## Production prerequisites
Independent security review and actual proof of containment, permission enforcement, asset provenance, conflict recovery and backup restore; team-approved exact versions, account rights, license and data policy. Explicit approval required. Current disposition: HOLD.

## Audit status and client extension
B-G0 and B-T01 source prerequisite remain BLOCKED after direct retrieval retries. B-G1–B-G4 and execution tests NOT TESTED; B-G5 and all execution/production HOLD. Desktop local MCP is an additional candidate under B-T07/B-T14 and RT-T03 of [traceability](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md); compatibility and containment must be demonstrated separately for each approved client. Do not connect any client or perform tests under this document update.

## Repository-only scope (v0.3.0)
Cases concern existing Blender Lab MCP and approved native clients, not an ACC adapter. No test or installation approved by this correction; B-G0 BLOCKED and execution HOLD.
