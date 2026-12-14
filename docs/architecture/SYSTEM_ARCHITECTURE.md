# Repository Operating Model — No Application

**Concept:** v0.3.0 | **Date:** 2026-12-14 | **Status:** repository-only direction confirmed; procedures proposed where not approved.

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. No software, connection, settings change or runtime test is authorized by this revision.

## Relationship of existing tools
```mermaid
flowchart TD
 H1[Developer 1] <--> G[GitHub: instructions, prompts, tasks, decisions]
 H2[Developer 2] <--> G
 H1 --> A1[Existing AI clients on PC 1]
 H2 --> A2[Existing AI clients on PC 2]
 A1 --> E1[Authorized local Unreal tools]
 A2 --> E2[Authorized local Unreal tools]
 H1 --> R[Human review and approved result references]
 H2 --> R
 R --> G
 E1 --> S[Approved game asset and source store - OPEN]
 E2 --> S
```
Arrows show human-directed information flow, not network connections or a custom execution service. Each PC retains its accounts and workspace. Optional Blender uses its regular workflow; MCP HOLD. Existing local tools may use qualified native interfaces after separate approval. No raw editor endpoint exposed between PCs.

| Responsibility | Existing mechanism |
|---|---|
| Project instructions and context | Versioned Markdown, approved context links |
| Task ownership and progress | GitHub Issues/Projects if approved, or Markdown records |
| AI selection | Human chooses approved client/model and scope |
| Handoff | Copy reviewed prompt into existing client, return result references |
| Permissions | Existing GitHub, OS and client account permissions; human approval |
| Game source/assets | Separate approved repository/store and local SSD workspaces |
| Verification | Reviewed diffs, manifests, tests and human sign-off |
| Recovery | Git history, independent backups, conflict review |

These are responsibilities, not software modules. Agree task and baseline -> assign owner/reviewer -> select existing AI -> share approved prompt/context -> authorized work -> review actual changes/evidence -> update status. No automatic execution from GitHub records. Stop on unknown provider, stale baseline, missing lock or uncertain outcome. Native tools enforce permissions; documentation cannot enforce file access.

See [client coordination](CLIENT_COORDINATION_ARCHITECTURE.md), [task templates](../specifications/COORDINATION_CONTRACTS.md), [trust boundaries](DEPLOYMENT_SECURITY_ARCHITECTURE.md), [storage](../policies/STORAGE_POLICY.md) and [verification](../testing/ARCHITECTURE_VALIDATION_PLAN.md).
