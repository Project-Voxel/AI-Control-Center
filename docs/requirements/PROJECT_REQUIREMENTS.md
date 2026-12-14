# Project Requirements

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Repository coordination documentation. Proposed procedures and existing-tool controls require team approval and separate verification.

## Baseline traceability
IDs R-01–R-08 are retained from [Master Concept](../concept/MASTER_CONCEPT.md). Additional IDs are proposed requirements, not approved commitments. All acceptance criteria below are planned.

| ID | Status | Requirement | Acceptance evidence |
|---|---|---|---|
| R-01 | Confirmed | Target Unreal Engine 5+ | Approved engine compatibility matrix and successful test on selected version |
| R-02 | Confirmed | Multiple human developers | Two distinct identities collaborate without cross-account privilege leakage |
| R-03 | Confirmed | Exclude Gemini | Provider inventory and routing tests show no Gemini target or fallback |
| R-04 | Intended | Evaluate native Unreal AI | Versioned official source review and capability proof for selected functions |
| R-05 | Provisional | Blender and compatible AI if available | Approved tool version and representative import/export round trip |
| R-06 | Provisional | Local SSD on multiple PCs | Two configurable workspace roots; clean checkout or restore verified |
| R-07 | Proposed | Shared project context, tasks, history, permissions | Task ownership and scoped context demonstrated with two accounts |
| R-08 | Proposed | GitHub collaboration and controlled synchronization | Reviewed change and conflict recovery demonstrated |
| R-09 | Proposed | AI capability discovery and task routing | Unsupported capabilities rejected; selected route recorded |
| R-10 | Proposed | Human approval for sensitive writes | Unauthorized write denied; authorized action auditable |
| R-11 | Proposed | Asset provenance and locking | Conflicting binary edit blocked or safely quarantined |
| R-12 | Proposed | Backup and recovery | Independent restore verified against manifest |
| R-13 | Proposed | Secret and privacy protection | No secret in public files, logs or unauthorized provider payloads |
| R-14 | Proposed | Failure handling | Interrupted operation preserves prior valid state and reports reason |
| R-15 | Proposed | Reproducible development setup | Versioned dependencies and documented clean setup on two PCs |

## Non-functional requirements
Security: least privilege, scoped credentials, explicit data classification and audit trail. Reliability: no silent overwrite, bounded retries and recoverable operations. Usability: visible task state, actionable errors and clear approvals. Portability: documented local paths and exact existing client/tool versions. Performance: establish workload, latency, disk and cost budgets with the team before acceptance; no invented targets.

## Requirement lifecycle
Record owner (role until assigned), status, rationale, acceptance case and evidence in each revision. Changes to confirmed requirements require team approval and traceability. The initial human coordination procedure is proposed, not qualified. No ACC product or application is planned. See [Scope](PROJECT_SCOPE.md) and [Roadmap](../ROADMAP.md).

## Audit traceability checkpoint
The [central traceability matrix](REQUIREMENTS_TRACEABILITY_MATRIX.md) maps all 15 existing IDs to specifications, risks, planned verification and required evidence. No wording or approval state has been changed. Proposed owner roles require assignment; all requirement acceptance remains OPEN and runtime validation NOT TESTED.

## Repository-only scope (v0.3.0)
R-09 means human selection from documented existing AI capabilities, not an automated router. R-07 is approved task/context records and existing access controls. R-10 requires human approval and actual native permissions; no custom enforcement claim. All 15 original requirement rows and approval states retained; operational acceptance remains OPEN. The user-confirmed repository-only scope supersedes software development.
