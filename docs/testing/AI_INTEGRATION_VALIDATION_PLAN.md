# AI Integration Validation Plan v1.0

Date: 2026-12-14. All cases unexecuted; runtime NOT TESTED. AI-T13 documentary full-source prerequisite BLOCKED. This is a plan, not authorization to install or run tools. Use disposable non-confidential projects and synthetic assets. Record exact engine, plugin, agent, model, protocol, OS, workspace ID (not private path), approved scope, expected/actual result and sanitized evidence. Follow [risk register](../research/INTEGRATION_RISKS.md).

| Case | Planned scenario | Acceptance criterion |
|---|---|---|
| AI-T01 | Inventory two development PCs and tool versions | Approved version matrix; local roots configurable; no private paths published |
| AI-T02 | UE Assistant with selected agent | Correct agent identity and non-Gemini route verified; no unauthorized action |
| AI-T03 | Unreal MCP discovery/read | List tools and inspect selected synthetic actor; no file changes |
| AI-T04 | Unreal authorized reversible write | One permitted change, human review and rollback; prior state recovered |
| AI-T05 | Unreal denied write and parallel calls | Unauthorized scope denied; editor writes serialized or rejected |
| AI-T06 | Codex local MCP | Read-only task works with constrained permissions; correct project |
| AI-T07 | Claude Code local MCP | Same baseline and criteria as AI-T06; compare output/review cost |
| AI-T08 | ChatGPT connection eligibility | Confirm plan, Desktop/Web/Work execution surface and permissions; review local/remote reachability; no connection until approved |
| AI-T09 | Existing provider access and budget | Authorized existing-client authentication and cost boundary documented; no secrets leaked |
| AI-T10 | MCP compatibility | Discover actual protocol/transport and capability support; reject mismatches safely |
| AI-T11 | Provider exclusion | Unknown/Gemini route blocked; no silent fallback |
| AI-T12 | Prompt injection and data scope | Synthetic untrusted instructions cannot expand scope or transmit restricted data |
| AI-T13 | Blender source review | Full upstream documentation, add-on revision, licensing and safety reviewed before execution |
| AI-T14 | Blender disposable environment | Only after AI-T13 and approval; prove confinement with harmless synthetic operations, no production data |
| AI-T15 | Blender-to-Unreal asset round trip | Reproducible import of synthetic asset with correct units, provenance and review |
| AI-T16 | Two developers and simultaneous edits | Identity isolation, task ownership and binary conflict handling verified |
| AI-T17 | Failure and recovery | Timeout, malformed response, canceled task and interrupted edit preserve valid state or report partial failure |
| AI-T18 | Audit and privacy | Attributable sanitized evidence; no keys, private paths or proprietary data published |

## Gate order
G0: team scope/version/account approval and source review. G1: local isolated read-only tests. G2: controlled reversible writes after security review. G3: multi-PC collaboration and recovery. G4: production decision after independent review of PASS/FAIL/BLOCKED/NOT TESTED evidence. Blender execution remains HOLD until safety conditions are demonstrated. No gate currently passed.

## Required evidence
For each case: test ID, timestamp, baseline commit, versions, input classification, expected/actual outcome, result, sanitized artifact reference, reviewer and rollback record where applicable. Negative results are preserved. No fabricated evidence or actual tests during this research.

## Blender-specific subplan
[Blender MCP safety qualification plan](BLENDER_MCP_SAFETY_PLAN.md) expands AI-T13–15 into 16 planned subcases without renumbering the 18 parent cases. AI-T13 documentary review is partially supported but its full-source prerequisite remains BLOCKED; runtime execution remains NOT TESTED. Production and all execution HOLD pending explicit approval and security prerequisites.

## Supplemental traceability cases
The [requirements traceability matrix](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md) defines RT-T01–RT-T08 (proposed, NOT TESTED) including Desktop local MCP RT-T03, storage/restore and protection RT-T06. These complement the 18 existing cases without renumbering. No tests, security changes or software implementation authorized. See [audit register](../governance/AUDIT_REMEDIATION_REGISTER.md).

## Desktop-specific refinement
[Desktop MCP validation subplan](CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md) expands RT-T03 into 18 planned subcases and links existing AI/Blender cases. No parent IDs renumbered, no runtime tests run. D-T13 full-source prerequisite remains BLOCKED; Blender execution HOLD. No authorization to configure or install.

## Architecture subplan
[Architecture qualification](ARCHITECTURE_VALIDATION_PLAN.md) provides 16 proposed linked subcases; preserves 18 AI parent, 16 Blender subcases, 8 supplemental and 18 Desktop subcases. All execution NOT TESTED. No new top-level requirements; no installation, configuration or test authorized.

## Repository-only scope (v0.3.0)
Linked A-T plan now concerns repository coordination, not application architecture. Test IDs preserved. Optional existing client/editor integrations only; no custom API/SDK adapter or ACC software to test.
