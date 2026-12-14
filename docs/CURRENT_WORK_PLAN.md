# Current Work Plan

Phase 01 — Concept and requirements. No implementation authorized.

1. Review the v0.2.3 concept with the development team.
2. Establish game scope, team roles, engine version and likely Blender version.
3. Verify official Unreal/Blender AI capabilities and supported access methods; exclude Gemini.
4. Inventory development PCs and SSD requirements without recording private machine details publicly.
5. Compare source control and asset locking approaches; define synchronization, backup and restore requirements.
6. Agree on AI provider access, human approval, security and public/private repository boundaries.
7. Define MVP, interfaces, architecture decisions and acceptance tests.
8. Obtain approval before creating application code, plugins, CI or external connections.

Exit criteria: agreed requirements and architecture, recorded decisions, approved implementation scope. No builds or tests have been executed.

## Documentation foundation
Draft specifications, policies and governance documents are now available via the [README](../README.md). Review them as part of step 1; do not treat their presence as team approval or technical validation. The license decision remains open. Record decisions and acceptance evidence before progressing to implementation.

## Technical discovery checkpoint — 2026-12-14
Initial documentary research for step 3 is recorded in [AI feasibility report](research/AI_FEASIBILITY_REPORT.md). Phase 01 remains active; Phase 02 research has begun without approving implementation. Review [sources](research/SOURCE_REGISTER.md), [risks](research/INTEGRATION_RISKS.md) and [validation plan](testing/AI_INTEGRATION_VALIDATION_PLAN.md). Next: confirm team requirements and exact versions, obtain full Blender source evidence, validate account eligibility and provider routing on paper, and agree the storage architecture. No installations, connections or runtime tests authorized by this update.

## Blender Lab follow-up — 2026-12-14
[Extended Blender research](research/BLENDER_LAB_MCP_RESEARCH.md) records the Released designation, latest indexed release v1.0.3, compatibility evidence and upstream weak-sandbox limitations. Direct full source retrieval remains blocked. [Blender safety plan](testing/BLENDER_MCP_SAFETY_PLAN.md) defines proposed gates and 16 planned subcases. AI-T13 remains BLOCKED pending full source/provenance review; all runtime cases remain NOT TESTED. No installation or implementation approved.

## AUD-001–AUD-010 remediation checkpoint — 2026-12-14
[Audit register](governance/AUDIT_REMEDIATION_REGISTER.md) records all ten dispositions. Phase 01 remains active; Phase 02 research is in progress without formal phase-entry approval. [Requirements traceability](requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md) maps all 15 requirements and adds 8 proposed verification cases. Next: review actual Desktop/client eligibility, exact engine versions, storage architecture and license; obtain full Blender source/package evidence or retain manual Blender; assign risk owners; obtain separate settings approval for [repository protection](governance/REPOSITORY_PROTECTION_REVIEW.md). No implementation or setting changes authorized. Full Blender source prerequisite BLOCKED; runtime NOT TESTED; execution and production HOLD. Dated source notes are not immutable upstream archives.

## Desktop MCP research checkpoint — 2026-12-14
[Research](research/CHATGPT_DESKTOP_MCP_RESEARCH.md) and [validation subplan](testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md) document local STDIO/Streamable HTTP, surface/account boundaries, Unreal experimental server and generic dispatcher risk, Blender bridge HOLD. Next: approve exact versions/modes and test scope, resolve storage decisions and verify operation-level restrictions before any connection. 18 new RT-T03 subcases NOT TESTED; no implementation or settings changes authorized.

## Coordination architecture checkpoint — 2026-12-14
[System design](architecture/SYSTEM_ARCHITECTURE.md), [decision register](architecture/ARCHITECTURE_DECISIONS.md) and [qualification plan](testing/ARCHITECTURE_VALIDATION_PLAN.md) are ready for review, not implementation. Next: storage/locking/backup research, team roles and private data boundary, exact client and engine versions, proposed ADR approval and scoped test authorization. No automatic client control, services or code implemented. No phase advancement.
