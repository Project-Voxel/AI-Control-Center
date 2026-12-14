# Repository Scope and Coordination Decisions

**Concept:** v0.3.0 | **Date:** 2026-12-14 | **Status:** repository-only direction confirmed; procedures proposed where not approved.

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. No software, connection, settings change or runtime test is authorized by this revision.

| ID | Decision / proposal | State |
|---|---|---|
| ADR-ACC-01 | GitHub repository central; existing AI clients | CONFIRMED direction |
| ADR-ACC-02 | Human prompt handoff and review; no custom SDK adapters | CONFIRMED scope; procedure PROPOSED |
| ADR-ACC-03 | Local execution per developer using existing tools | PROPOSED |
| ADR-ACC-04 | Public docs only; restricted game data/private records elsewhere | REQUIRED privacy boundary; location OPEN |
| ADR-ACC-05 | No ACC application, dashboard, database, service or framework | CONFIRMED exclusion |
| ADR-ACC-06 | Existing native editor interfaces only when independently qualified | PROPOSED; no custom bridge development |
| ADR-ACC-07 | Exclude Gemini and unknown/unapproved routes | CONFIRMED constraint |
| ADR-ACC-08 | Human approval + existing platform permission enforcement | PROPOSED |
| ADR-ACC-09 | Single owner of binary changes; authoritative asset store/lock | PROPOSED; storage OPEN |
| ADR-ACC-10 | Blender MCP execution HOLD; manual Blender optional | Existing HOLD |
| ADR-ACC-11 | Evidence-based closure; reconcile before retry | PROPOSED |
| ADR-ACC-12 | Application stack, hosting, installer and software roadmap | NOT APPLICABLE / superseded |

Previous application-oriented design retained in Git history at a0c53af56af7b2a943f6cc6c8130fac89b367bc86692089ed1deab948881be26; these records supersede it. IDs retained. No new software, service or security setting approval follows. Remaining decisions: engine/game scope, roles, existing tool eligibility, private data location, storage/locking, license, backup targets and qualification. See [scope](../requirements/PROJECT_SCOPE.md) and [roadmap](../ROADMAP.md).
