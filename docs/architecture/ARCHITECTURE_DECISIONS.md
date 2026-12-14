# Architecture Decision Register

**Revision:** 1.0-draft | **Date:** 2026-12-14 | **Concept:** v0.2.3 | **State:** DESIGNED / approval OPEN / NOT IMPLEMENTED / NOT TESTED

Design only. No configuration, code, infrastructure, provider connection or security setting changes authorized. Gemini excluded. Starting checkpoint: 0630bd8d863c1b25d58434780b00c46d446b77c878a6d6b9137cf6d66fe4d2fb.

All entries PROPOSED unless explicitly marked existing confirmed constraint. Approval must be recorded with owner, date, alternatives, rationale and evidence. No implementation authorization.
| ID | Proposed decision | Alternative / reason | Status |
|---|---|---|---|
| ADR-ACC-01 | Reuse existing AI clients, coordinate task metadata | New AI engine/UI duplicates supported tools; manual-first reduces risk | PROPOSED; user requested design direction, implementation OPEN |
| ADR-ACC-02 | Manual handoff first; SDK-owned sessions later | GUI automation/undocumented APIs fragile and unsafe | PROPOSED |
| ADR-ACC-03 | Local-first execution per PC | Central editor proxy increases network exposure | PROPOSED |
| ADR-ACC-04 | Private shared coordination metadata, public reviewed docs only | Public task/context store exposes game details | PROPOSED; hosting/store OPEN |
| ADR-ACC-05 | Modular monolith or lightweight manual coordinator initially | Microservices premature; no stack chosen | PROPOSED |
| ADR-ACC-06 | Native editor interfaces before custom bridge | Custom mediation only when enforceable controls are missing | PROPOSED |
| ADR-ACC-07 | Explicit route allowlist and no unknown fallback | Existing R-03 excludes Gemini | CONFIRMED constraint; implementation OPEN |
| ADR-ACC-08 | Human approval + actual execution-boundary enforcement | UI policy alone insufficient | PROPOSED |
| ADR-ACC-09 | Single owner per binary asset, authoritative version/locking | Live folder mirroring risks conflict | PROPOSED; Git LFS/Perforce/other OPEN |
| ADR-ACC-10 | Keep Blender MCP on HOLD | Manual asset creation remains option; source and isolation gaps | Existing safety HOLD |
| ADR-ACC-11 | Evidence-based closure and no uncertain-write replay | Agent success text insufficient | PROPOSED |
| ADR-ACC-12 | Defer language/framework/database/deployment choice | Select after storage, identity, SDK and workload proof | OPEN |

## Technology evaluation plan
Compare a Windows-oriented native desktop option, a cross-platform desktop option, and minimal local application with private coordination backend. Assess supported SDK language/runtime, deployment/update burden, accessibility, OS isolation, IPC, dependency lifecycle, offline behavior, testability and licensing. No winner or numeric score without agreed weights and proof. Database options (embedded local metadata vs transactional shared store) depend on concurrency and hosting; GitHub may track reviewed documents but is not assumed to be a transactional task/lease database. No external website or cloud service required by the design.

## Decision gates
G-A0 team scope, approved requirements/roles and open decisions; G-A1 source/version and storage options; G-A2 contracts and threat model review; G-A3 isolated manual/SDK proof after separate authorization; G-A4 multi-PC qualification; G-A5 production approval. All gates OPEN or NOT TESTED, no phase entry authorized. See [system architecture](SYSTEM_ARCHITECTURE.md) and [validation](../testing/ARCHITECTURE_VALIDATION_PLAN.md).
