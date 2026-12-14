# Existing AI Client Coordination Architecture

**Revision:** 1.0-draft | **Date:** 2026-12-14 | **Concept:** v0.2.3 | **State:** DESIGNED / approval OPEN / NOT IMPLEMENTED / NOT TESTED

Design only. No configuration, code, infrastructure, provider connection or security setting changes authorized. Gemini excluded. Starting checkpoint: 0630bd8d863c1b25d58434780b00c46d446b77c878a6d6b9137cf6d66fe4d2fb.

## Integration ladder
| Level | Mechanism | Approval / limitation |
|---|---|---|
| L0 | Human transfers a reviewed task bundle to existing UI; returns result references | Default MVP; no automatic access to existing chats |
| L1 | Approved local Codex SDK or Claude Agent SDK/CLI session | Separate authorized credentials, exact version, scope and lifecycle; not a takeover of an existing UI |
| L2 | Optional Codex app-server adapter for richer session/event handling | Only if L1 cannot meet requirements; different protocol from MCP, no new UI replacement needed |
| L3 | Custom editor mediation or narrow integration where native controls insufficient | Defer until gap proven; no generic remote shell or raw endpoint exposure |

All levels are proposed. Official documentation supports programmability for Codex [S13,S43] and Claude Code [S17,S44]; actual account and licensing eligibility OPEN. Desktop/Codex same-host developer settings [S45] do not imply cross-PC shared history or arbitrary control over UI. The older Codex MCP server interface is removed [S46]. No assumption that MCP itself is an agent-control API.

## Client selection
| Client | Intended strengths | Handoff / adapter boundary |
|---|---|---|
| ChatGPT Desktop interactive | Planning, requirements, conceptual review, local tools in eligible mode | L0 reviewed prompt and returned references; do not scrape UI or read personal history |
| Codex CLI/IDE/Desktop agent | C++, docs, controlled repository tasks | L0 or L1 SDK-owned session; app-server L2 optional, local only |
| Claude / Claude Code | Analysis, coding, independent review | L0 or authorized Agent SDK/CLI L1; Claude chat UI is not a generic control API |
| Unreal Assistant | Native ACP integration with supported agents | Local user workflow; ACP distinct from MCP, verify engine/provider |
| Unreal MCP | Editor tools, not an AI model | Experimental, unauthenticated; local controlled toolset only |
| Blender MCP | Potential asset toolset | Source review BLOCKED, execution HOLD; manual Blender alternative |

## Routing rules
1. Classify task intent, data, target, effects and approval. Check actor/project/device and baseline. 
2. Filter candidate capabilities by exact version, execution surface, provider identity, permitted tool scope, cost budget, availability and isolation. Unknown/forbidden routes rejected; Gemini never selected or fallback.
3. Human selects or confirms permitted route; never switch provider silently. One executor per task mutation; parallel read-only reviews allowed only with separate scoped sessions and approved context.
4. Send minimal versioned task package via L0, or start a new approved SDK-owned session at L1. Keep session IDs local or privately scoped. Human reviews prompts and sensitive operations. Do not copy entire histories between providers.
5. Collect a structured result and evidence, not just free-form completion. Independent reviewer checks requirement and baseline; use existing PR/asset review process.
6. On error/cancel, stop further dispatch; confirm actual state before any retry or handoff. No automatic replay of ambiguous writes.

## Example scenarios
Planning: developer asks ChatGPT to propose gameplay requirements, returns sanitized proposal for human approval. Code: coordinator assigns approved C++ task to Codex SDK candidate on PC1; Claude Code reviewer reads an approved diff in separate session, never overwrites it. Unreal: authorized local client inspects synthetic scene; actual tool subset and instance checked, no generic dispatcher in read-only scope. Blender: manual asset authoring until qualification; reviewed export then controlled Unreal import, no AI execution during HOLD.

## Programmatic boundary
Codex SDK can manage new/continued SDK threads; app-server offers richer protocol for events and approvals [S13,S43]. Claude Agent SDK and noninteractive CLI provide programmatic agent workflows [S17,S44]. Use sanctioned authentication and review terms before adoption; never assume consumer subscriptions allow third-party service integration. No reverse engineering, undocumented desktop hooks, credential extraction or unapproved automation. No external API or paid plan selected. Keep SDK adapters replaceable; version and capability negotiation at startup. See [contracts](../specifications/COORDINATION_CONTRACTS.md) and [Desktop research](../research/CHATGPT_DESKTOP_MCP_RESEARCH.md).
