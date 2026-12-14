# Existing Tool and Data Security Boundaries

**Concept:** v0.3.0 | **Date:** 2026-12-14 | **Status:** repository-only direction confirmed; procedures proposed where not approved.

AI Control Center (ACC) is a central GitHub repository for human coordination of AI-assisted game development, not a standalone application. No custom dashboard, AI engine, router, SDK adapter, database, backend, installer or updater is planned. No software, connection, settings change or runtime test is authorized by this revision.

No ACC application is deployed. Boundaries of existing tools and human workflows:
| Area | Data and control |
|---|---|
| Public ACC GitHub | Reviewed public documentation; no private game assets, accounts or chat history |
| Approved restricted location | Private task/context/evidence; authorized team members; location OPEN |
| Developer PC / SSD | Individual account and OS permissions; approved roots |
| Isolated test environment | Synthetic data, restricted process/network, no production mounts |
| External AI provider | Minimal approved context, verified non-Gemini route, account eligibility/terms |
| Asset store / backups | Approved version control, locking, independent recovery; choice OPEN |

Humans review scope; existing GitHub/OS/client/asset-store controls enforce actual access. Documentation, prompts, tool annotations and client allowlists are not security boundaries. Unreal MCP is Experimental, local and unauthenticated [S01]; generic dispatch must not defeat operation-level restrictions. Do not expose raw editor endpoints across PCs, LAN, WSL/VM or Internet. If native controls and independent isolation cannot demonstrate safety, use manual tools rather than build an ACC bridge. Blender weak sandbox is not containment [S29]; B-G0 BLOCKED and execution HOLD.

Individual credentials, protected storage, no cross-PC credential sync/private chat copying. Local MCP does not mean local inference. Review provider data handling, egress, asset rights and version provenance. Stop on unknown provider, unauthorized access or uncertain write; preserve private evidence and restore approved state before retry. No settings changed. See [security policy](../../SECURITY.md), [risks](../research/INTEGRATION_RISKS.md) and [repository protection](../governance/REPOSITORY_PROTECTION_REVIEW.md).
