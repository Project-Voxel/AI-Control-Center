# Human Task, Prompt and Evidence Templates

**Concept:** v0.3.0 | **Date:** 2026-12-14 | **Status:** repository-only direction confirmed; procedures proposed where not approved.

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. No software, connection, settings change or runtime test is authorized by this revision.

Copyable Markdown/text records, not APIs, schemas, executable contracts or a database design. Use approved GitHub Issues/Projects or Markdown for non-confidential items; authorized restricted workspace for game-sensitive content. No live tasks or GitHub features created merely because templates exist.

## Task packet (copy into selected existing AI client)
```text
Task ID / owner / reviewer:
Objective and requirement references:
Target project, repository, branch/commit or approved local reference:
Approved context and source versions:
Selected client/model/provider:
Allowed files, actions and permissions:
Prohibited actions/data:
Dependencies, asset owner and lock/revision:
Expected deliverable and acceptance criteria:
Approval reference and stop conditions:
```

## Specialist prompts
| Role | Prompt to append to task packet |
|---|---|
| Project planner | Break goal into dependencies, human-owned tasks, risks and acceptance criteria. Do not implement or assume missing approvals. |
| Unreal developer | Inspect authorized Unreal version/scope. Propose minimal C++/Blueprint changes; only execute permitted actions. Report build/test evidence, not assumed success. |
| Blender/asset specialist | Prepare asset workflow with units, naming, materials, provenance and reviewed export/import. Blender MCP HOLD; do not execute AI-generated Blender code. |
| Code reviewer | Review only approved diff against requirements, security and performance. Report severity, evidence and correction; do not overwrite author's files. |
| QA reviewer | Identify reproducible tests, expected/observed results and evidence. Mark unexecuted cases NOT TESTED. |
| Repository maintainer | Inspect baseline and approved paths, check links/privacy, preserve history; no settings changes without explicit approval. |

## Result and handoff
```text
Task ID / baseline / actor / selected client and version:
Outcome: PASS / FAIL / BLOCKED / NOT TESTED (with scope):
Changed files or approved references:
Actual checks, results, evidence and reviewer:
Asset provenance, lock/revision and transfer manifest if applicable:
Uncertainty, errors, remaining risks and recovery:
Next human decision / next task:
```
Never publish private prompts, credentials, local paths or proprietary game details. Verify results independently.

## Human-maintained states
OPEN -> ASSIGNED -> READY (approval checked) -> IN_PROGRESS -> REVIEW -> VERIFIED -> CLOSED. BLOCKED/REJECTED/UNCERTAIN/CANCEL_REQUESTED/CANCELED as needed. Canceled does not imply rollback. Human reconciles uncertain effects before retry. Preserve prior record revisions and review comments; no automated state machine/event service. One owner per asset; if actual lock enforcement unavailable, coordinate exclusive human ownership and reviewed publish. Human convention is not a technical lock.

See [collaboration](COLLABORATION_SPEC.md), [master prompt](../MASTER_PROMPT.md), [client handoff](../architecture/CLIENT_COORDINATION_ARCHITECTURE.md) and [sync](SYNCHRONIZATION_SPEC.md).

## Skill-based handoff
Use the [central skills index](../../skills/README.md) for specialist procedures beyond the short prompts above. Record skill name/version and approved Git revision in the task packet and result. The [usage guide](../../skills/USAGE.md) explains manual and native client-specific routes. No automatic execution, delegation or extra privileges.
