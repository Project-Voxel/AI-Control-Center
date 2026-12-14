# Master Concept v0.2.3

Date: 2026-12-14. Status: concept, not implemented.

## Purpose
Coordinate AI-assisted game development for a team using Unreal Engine 5+. Human developers remain responsible for creative direction, approvals and changes. The center should use existing application AI capabilities where appropriate rather than reimplement them.

## Requirements and decisions
| ID | Requirement | Status |
|---|---|---|
| R-01 | Unreal Engine 5+ | Confirmed |
| R-02 | Multiple developers | Confirmed |
| R-03 | No Google Gemini integration | Confirmed |
| R-04 | Evaluate native Unreal AI capabilities | Intended |
| R-05 | Blender and compatible AI capabilities if available | Provisional |
| R-06 | Local SSD workspaces on multiple PCs | Provisional |
| R-07 | Shared project context, tasks, history and permissions | Proposed |
| R-08 | GitHub collaboration and controlled synchronization | Proposed |

## AI ecosystem
Candidate external tools: ChatGPT/Codex, Claude/Claude Code and optional local AI. Gemini is excluded. Unreal Assistant and Unreal MCP are candidates to investigate against the selected engine version. Blender native AI, add-ons or MCP are conditional candidates; their availability, official support, security and compatibility must be verified before adoption. No integration is claimed working. MCP is an interface protocol, not an AI model.

## Collaboration
Each developer may have an independent account and local workspace. Shared context should be explicitly scoped to the project. Proposed roles: owner, administrator, developer, designer, artist and tester. Task ownership, permissions, audit logs, human review and conflict prevention should be defined before automated writes. No shared credentials.

## Asset workflow
Blender source assets → controlled export → validation and asset registry → Unreal import → human review. Keep source and derived assets traceable. Game runtime AI is separate from development AI and is outside the present scope unless approved.

## Storage
Each PC may use a different local SSD root. Keep paths configurable and use project-relative paths where possible. GitHub is a candidate for code and documentation; evaluate Git LFS, Perforce or another controlled asset store for binary assets and locking. Do not synchronize caches, generated build outputs or secrets by default. Local copies are not substitutes for independent backups.

## Security
The repository is public. Do not publish private game data, credentials, personal conversation history, machine details or proprietary assets. External AI access must be scoped; agent actions should be attributable and subject to human approval for destructive or sensitive operations.

## Open decisions
Game concept and scope; engine and Blender versions; AI tools and access methods; hosting topology; source-control/asset storage; licensing; permissions; synchronization and backup policy; MVP and acceptance criteria. No technical integrations have been tested.
