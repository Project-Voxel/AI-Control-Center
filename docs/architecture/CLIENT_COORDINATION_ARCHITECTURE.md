# Human Coordination of Existing AI Clients

**Concept:** v0.3.0 | **Date:** 2026-12-14 | **Status:** repository-only direction confirmed; procedures proposed where not approved.

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. No software, connection, settings change or runtime test is authorized by this revision.

| Existing tool | Candidate use | Boundary |
|---|---|---|
| ChatGPT Desktop | Planning, design, research, review, eligible native local MCP | User-controlled session; no arbitrary chat access |
| Codex CLI/IDE/Desktop | Authorized game code, documentation and Git tasks | Existing session and permissions; no custom wrapper |
| Claude / Claude Code | Analysis, coding, independent review | Existing client, approved account/context |
| Unreal Assistant | Native editor support through supported agents/ACP | Verify engine version, route and capabilities |
| Unreal MCP | Existing local editor interface | Experimental and unauthenticated; isolated qualification first |
| Blender | Optional regular asset workflow | MCP execution HOLD until source and containment verified |

[AI research](../research/AI_FEASIBILITY_REPORT.md) and [Desktop research](../research/CHATGPT_DESKTOP_MCP_RESEARCH.md) retain vendor SDK/app-server information solely as reference. No custom orchestration or application planned. MCP is not automatic chat synchronization or a general agent-control API.

## Human handoff
1. Read approved instructions and baseline. Assign task ID, owner, reviewer and permitted target.
2. Classify data; check exact existing client/account/model, permissions, versions, cost/terms. Exclude Gemini and unknown routing.
3. Manually choose client and copy reviewed [task template](../specifications/COORDINATION_CONTRACTS.md) with minimal approved context. No full private conversation transfer.
4. Human directs authorized work in existing client. Independent review session if useful. No two agents editing same files at once; no automatic provider switch.
5. Return changed-file references, diff, tests, limitations and evidence; reviewer validates acceptance. Only reviewed non-confidential material in public ACC.
6. If canceled, timed out or uncertain, verify actual state and reconcile before retry.

Examples: ChatGPT proposes gameplay requirements; Codex works on an explicitly authorized C++ task; Claude reviews the approved diff without overwriting; Unreal inspection separately authorized in disposable project; optional Blender exports reviewed before import. No connections authorized here.
