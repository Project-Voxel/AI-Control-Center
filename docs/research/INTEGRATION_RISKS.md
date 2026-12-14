# AI Integration Risk Register v1.3

Date: 2026-12-14. All controls proposed, none implemented. Severity is a preliminary design estimate. See [source register](SOURCE_REGISTER.md).

| ID | Severity | Risk | Proposed gate / mitigation | Proposed owner role | Treatment state | Residual risk |
|---|---|---|---|---|---|---|
| AI-R01 | Critical | Unreal MCP local endpoint lacks own authentication [S01] | Loopback only; trusted local processes; narrow toolsets; no remote forwarding without enforced access control | Engine lead + Security reviewer | OPEN / proposed only | Critical (conservative, unverified) |
| AI-R02 | Critical | Blender Lab executes unrestricted Python [S04,S07] | HOLD execution/production; weak_sandbox.py is not containment [S29]; isolate disposable VM/account, no secrets/production mounts, restrict network; review source and prove containment | Asset lead + Security reviewer | OPEN / prerequisite BLOCKED | Critical (conservative, unverified) |
| AI-R03 | High | Prompt injection via tools, assets or docs | Treat tool output as data; allowlisted operations, approval, validation and constrained scopes | Security reviewer | OPEN / proposed only | High (conservative, unverified) |
| AI-R04 | High | Unapproved provider or Gemini fallback | Explicit route allowlist; verify backend/provider identity; fail closed if unknown | Integration lead | OPEN / proposed only | High (conservative, unverified) |
| AI-R05 | High | Cross-developer access or conflicting edits | Individual identities, least privilege, ownership and binary locking; audit and preserve conflicts | Collaboration lead | OPEN / proposed only | High (conservative, unverified) |
| AI-R06 | High | Experimental UE tools and version drift | Pin exact versions; disposable project; revalidate tool schemas, rollback and compatibility | Engine lead | OPEN / proposed only | High (conservative, unverified) |
| AI-R07 | High | Private project content sent to external provider | Data classification, approved context and retention review; no secrets or proprietary assets in public repo | Security reviewer | OPEN / proposed only | High (conservative, unverified) |
| AI-R08 | Medium | Account/billing/terms mismatch | Verify entitlements and API terms; individual credentials, explicit cost caps; no purchases now | Project owner | OPEN / proposed only | Medium (conservative, unverified) |
| AI-R09 | High | Cloud client cannot access local editor; unsafe tunnel | Keep local-first; approved authenticated gateway only if necessary; verify secure tunnel eligibility | Integration lead + Security reviewer | OPEN / proposed only | High (conservative, unverified) |
| AI-R10 | High | MCP version/transport mismatch or unsupported capability | Negotiate actual client/server support; deny unsupported actions; no assumption of uniform implementation | Integration lead | OPEN / proposed only | High (conservative, unverified) |
| AI-R11 | High | Parallel calls, stale state, partial editor write | Serialize per editor; validate baseline; reversible test changes; audit partial failure | Engine lead | OPEN / proposed only | High (conservative, unverified) |
| AI-R12 | Medium | AI generated asset/code rights and quality | Provenance, license and independent review before importing/distributing | Asset lead | OPEN / proposed only | Medium (conservative, unverified) |
| AI-R13 | Medium | Inaccessible Blender full source and uncertain version | Obtain full official material, pin add-on revision and inspect code before any test | Asset lead | OPEN / prerequisite BLOCKED | Medium (conservative, unverified) |
| AI-R14 | Medium | Obsolete Codex MCP server interface | Retain removal evidence as reference; use supported existing clients, no custom SDK/app-server adapter | Integration lead | OPEN / proposed only | Medium (conservative, unverified) |
| AI-R15 | High | Blender package/tag/manifest mismatch or stale index [S20–S23,S26] | Pin and verify actual release artifacts and provenance; do not infer package defect | Asset lead | OPEN / prerequisite BLOCKED | High (conservative, unverified) |
| AI-R16 | High | Blender TCP bridge access and authorization unproven [S25] | No remote exposure; independently prove effective process/VM boundary; client approvals alone insufficient | Security reviewer | OPEN / prerequisite BLOCKED | High (conservative, unverified) |
| AI-R17 | High | Scene inspection or screenshots disclose project data [S24] | Synthetic assets, output review and explicit approved provider/data policy | Asset lead + Security reviewer | OPEN / proposed only | High (conservative, unverified) |

## Stop conditions
Unknown provider routing, untrusted executable/add-on, exposed unauthenticated endpoint, unapproved outbound data, insufficient permissions, unexpected writes or unresolved binary conflict: stop affected operation, preserve evidence and report BLOCKED. No production authorization follows from a documentation PASS.

## Blender-specific qualification
See [extended report](BLENDER_LAB_MCP_RESEARCH.md) and [safety gates](../testing/BLENDER_MCP_SAFETY_PLAN.md). All mitigation measures remain proposed; full source review is BLOCKED and no runtime test is passed.

## Audit risk governance
Owner roles are proposed, not assigned. No mitigation has been implemented or verified; residual estimates therefore conservatively retain original severity and are not accepted. Target residual levels and acceptance criteria require team decision and actual control evidence. Review per selected version/client, assign named accountable owners privately and record review date, status, evidence, residual impact/likelihood and acceptance decision. Desktop local MCP adds another possible client surface under AI-R01,R03,R07,R09,R10,R16; no security reduction is assumed. The repository protection gap AUD-005 is tracked separately in [protection review](../governance/REPOSITORY_PROTECTION_REVIEW.md) and [audit register](../governance/AUDIT_REMEDIATION_REGISTER.md); no extra AI risk IDs were introduced. See [requirement/test mapping](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md).

## Desktop-specific risk refinements
No new AI risk IDs; existing risks remain OPEN, residual severity unchanged and proposed roles unassigned.
| Existing risk | New evidence / proposed qualification |
|---|---|
| AI-R01,R03,R10 | Unreal meta-tool dispatcher can select underlying actions by arguments; client allowlist is not a sufficient security boundary. Require effective operation-level restriction, independent boundary proof and D-T07. |
| AI-R06 | S01/S41 conflict about default startup; inspect actual version/settings rather than assume inactive server (D-T05). |
| AI-R07,R09,R17 | Local transport is not offline model execution; validate executor, approved egress, classified context and screenshot/path minimization (D-T02,T04,T12,T18). |
| AI-R02,R13,R15,R16 | Blender STDIO launcher and TCP add-on remain separate trust boundaries; full source BLOCKED, no execution (D-T13–15). |
| AI-R05,R11 | Shared config same host only; instance identity, serialized writes, stale catalog/timeouts and two-PC isolation (D-T03,T10,T11,T17). |

See [Desktop research](CHATGPT_DESKTOP_MCP_RESEARCH.md) and [Desktop validation subplan](../testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md). All mitigation proposals unimplemented.

## Repository-only scope (v0.3.0)
Existing risk IDs/severity and historical research retained. Human task routing and native platform permissions replace proposed automated orchestration. AI-R14 is a reference compatibility risk if relevant to existing tools; no custom adapter planned. No risk control qualified. Blender remains HOLD.
