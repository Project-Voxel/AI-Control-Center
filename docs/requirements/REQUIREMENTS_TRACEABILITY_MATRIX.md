# Requirements Traceability Matrix

**Revision:** 1.0 | **Date:** 2026-12-14 | **Concept baseline:** v0.2.3

Documentation and planning only. No software or security settings changed. Proposed responsibilities and controls require team approval.

## Purpose and status
Authoritative mapping for [R-01–R-15](PROJECT_REQUIREMENTS.md), existing specifications, [risk register](../research/INTEGRATION_RISKS.md), [AI validation cases](../testing/AI_INTEGRATION_VALIDATION_PLAN.md), [Blender subcases](../testing/BLENDER_MCP_SAFETY_PLAN.md) and supplemental verification cases below. Requirement wording and approval states remain unchanged. The owner roles are proposed, not assigned to people. Design coverage is not operational compliance. All execution evidence is NOT TESTED; AI-T13/B-T01 documentary prerequisite is BLOCKED. No acceptance criterion is claimed passed.

## Traceability matrix
| Requirement | Baseline state | Specification / policy | Risks | Verification cases | Expected acceptance evidence | Proposed owner |
|---|---|---|---|---|---|---|
| R-01 Unreal Engine 5+ | Confirmed | AI, ARCH | AI-R01,R06,R10 | AI-T01,T02,T03; RT-T01 | Approved exact engine/version matrix, editor read-only proof | Engine lead |
| R-02 Multiple developers | Confirmed | COL, SEC | AI-R05,R07,R16 | AI-T16,T18; RT-T02 | Two independent identities, access isolation and reviewed task handoff | Collaboration lead |
| R-03 No Gemini | Confirmed | AI, SEC | AI-R04 | AI-T02,T11; B-T06 | Verified route identity, rejection of excluded/unknown provider and fallback | Integration lead |
| R-04 Native Unreal AI | Intended | AI, ARCH | AI-R01,R06,R09,R11 | AI-T02,T03,T04,T05; RT-T01,T03 | Version-specific capability evidence and reversible approved editor workflow | Engine lead |
| R-05 Blender and compatible AI | Provisional | AI, ASSET | AI-R02,R12,R13,R15,R16,R17 | AI-T13,T14,T15; B-T01–B-T16 | Exact source/release review; containment; representative asset round trip | Asset lead |
| R-06 Multi-PC SSD workspace | Provisional | STORE, SYNC | AI-R05,R07,R11 | AI-T01,T16; RT-T04,T05 | Independent configurable roots, clean checkout/restore with verified manifest | Storage lead |
| R-07 Shared context/tasks/history/permissions | Proposed | COL, AI, SEC | AI-R03,R05,R07 | AI-T12,T16,T18; RT-T02 | Task ownership and scoped context across two accounts | Collaboration lead |
| R-08 GitHub and synchronization | Proposed | COL, SYNC, PROTECT | AI-R05,R11 | AI-T16,T17; RT-T05,T06 | Reviewed change, verified transfer and conflict recovery | Repository maintainer |
| R-09 AI capability discovery/routing | Proposed | AI | AI-R04,R06,R09,R10,R14 | AI-T06,T07,T10,T11; RT-T03,T07 | Unsupported route rejected, selected capability and version recorded | Integration lead |
| R-10 Human approval for sensitive writes | Proposed | AI, COL, SEC | AI-R01,R02,R03,R11,R16 | AI-T04,T05,T12; B-T05,T10,T12; RT-T03 | Denied unauthorized write; approved action attributable and reversible | Security reviewer |
| R-11 Asset provenance and locking | Proposed | ASSET, STORE, SYNC | AI-R05,R11,R12,R17 | AI-T15,T16; B-T15,T16; RT-T05,T08 | Binary conflict prevented or preserved; traceable source/export/import | Asset lead |
| R-12 Independent backup/recovery | Proposed | STORE, SYNC | AI-R05,R11 | AI-T17; RT-T04,T05 | Independent restore verified against manifest and recovery objectives | Storage lead |
| R-13 Secrets/privacy protection | Proposed | SEC, STORE, AI, COL | AI-R01,R02,R03,R07,R08,R09,R16,R17 | AI-T09,T12,T18; B-T03,T04,T05,T08,T11; RT-T02,T03 | No unauthorized data disclosure in synthetic boundary tests and reviewed evidence | Security reviewer |
| R-14 Failure handling | Proposed | AI, SYNC, STORE | AI-R06,R10,R11,R14,R15 | AI-T05,T10,T17; B-T13; RT-T05 | Prior valid state preserved or explicit partial failure and recovery | Integration lead |
| R-15 Reproducible development setup | Proposed | ARCH, STORE, AI, ASSET | AI-R06,R08,R10,R12,R13,R14,R15 | AI-T01,T09,T10,T13; B-T01,T02; RT-T04,T07,T08 | Versioned dependencies, exact versions and reproducible clean setup on two PCs | Technical lead |

Risk/test prefixes in compact cells inherit the first full prefix (e.g. AI-R01,R06 = AI-R01 and AI-R06). Blender subcases refine existing parent cases; they are not independent acceptance of all AI functions. Conditional requirements are applicable only if adopted; keep N/A rationale and approval if a candidate is rejected, rather than silently deleting it.

## Specification key
- AI: [AI integration](../specifications/AI_INTEGRATION_SPEC.md); ARCH: [architecture](../architecture/REPOSITORY_STRUCTURE.md)
- COL: [collaboration](../specifications/COLLABORATION_SPEC.md); SEC: [security](../../SECURITY.md)
- STORE: [storage policy](../policies/STORAGE_POLICY.md); SYNC: [synchronization](../specifications/SYNCHRONIZATION_SPEC.md)
- ASSET: [asset pipeline](../specifications/ASSET_PIPELINE.md); PROTECT: [repository protection review](../governance/REPOSITORY_PROTECTION_REVIEW.md)

## Supplemental verification cases (proposed, NOT TESTED)
| ID | Scenario | Acceptance / future evidence |
|---|---|---|
| RT-T01 | Engine compatibility and baseline | Team-approved exact UE version, documented feature maturity, verified non-confidential editor workflow on selected PC(s) |
| RT-T02 | Identity and scoped context | Distinct test users; denied cross-project reads/writes; role revocation effective; attributable sanitized audit record |
| RT-T03 | ChatGPT Desktop and local boundary | Verify eligibility, exact client, local executor, MCP transport/schema, route exclusion, scoped tools, no unauthorized process/file access or remote exposure; approved reversible synthetic action only after read-only gate |
| RT-T04 | Workspace setup and independent restore | Two configurable roots; pinned dependencies; restore known files from independent backup, matching manifest; approved RPO/RTO measured |
| RT-T05 | Storage transfer and failure recovery | Synthetic new/changed/locked binary, stale baseline, low disk, interrupted copy, checksum mismatch, offline conflict, denied permission; preserve prior valid state and record recovery |
| RT-T06 | Reviewed repository change and protection | After explicit settings approval, demonstrate PR review path; unauthorized direct update, force push and branch deletion prevented using safe dedicated test fixture; retain review and rules evidence |
| RT-T07 | Existing AI client compatibility | Approved identity, version, cost cap, existing client lifecycle and supported transport; refuse unsupported operations and never require paid access before approval |
| RT-T08 | Asset reproducibility and provenance | Approved versions, license, source/export/import manifest, units and dependencies; reproducible round trip; preserve binary conflict and previous version |

## Evidence register contract
For every requirement/case, record approved applicability, assigned owner, case ID, execution status, dated baseline commit, environment/version identifiers, input classification, expected and actual result, sanitized evidence path/hash, reviewer, open defects and acceptance decision. Statuses: NOT TESTED, PASS, FAIL, BLOCKED; requirement acceptance is separate (OPEN, ACCEPTED, REJECTED, N/A with rationale). All R-01–R-15 acceptance decisions remain OPEN. No runtime evidence exists. Research evidence is linked via the [source register](../research/SOURCE_REGISTER.md) and [source evidence notes](../research/SOURCE_EVIDENCE_SNAPSHOTS.md); it is not acceptance evidence.

## Maintenance
Update links when requirements, risks, cases or decisions change. Require a human review before accepting a requirement. Quantitative performance, storage/restore, cost and usability budgets remain OPEN; agree them before qualification. No implementation authorized by this matrix.

## Desktop RT-T03 refinement
[Desktop MCP validation subplan](../testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md) adds D-T01–D-T18 as subcases, not new requirements. Applies to R-01,02,03,04,05,07,09,10,13,14,15 as relevant. Existing 15 requirement rows and 8 supplemental cases unchanged. All acceptance OPEN; runtime NOT TESTED; D-T13 documentary prerequisite BLOCKED. See [research](../research/CHATGPT_DESKTOP_MCP_RESEARCH.md).

## Architecture qualification refinement
[Architecture plan](../testing/ARCHITECTURE_VALIDATION_PLAN.md) adds A-T01–A-T16 proposed linked subcases across R-01–R-15; see [system architecture](../architecture/SYSTEM_ARCHITECTURE.md) and [contracts](../specifications/COORDINATION_CONTRACTS.md). Existing 15 requirement rows and 8 supplemental cases unchanged; no requirement accepted. All execution NOT TESTED, Blender prerequisite BLOCKED.

## Repository-only scope (v0.3.0)
All 15 original requirement rows retained. R-09 is manual AI-client selection, R-07 is reviewed GitHub/approved private records, and R-10 uses existing permission controls and human review. A-T01–A-T16 qualify human coordination and existing tools, not an ACC application. No custom SDK adapter, service, database or automated router is a requirement. All operational acceptance OPEN, execution NOT TESTED; Blender source BLOCKED.
