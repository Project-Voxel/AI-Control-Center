# Security Policy

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Repository coordination documentation. Proposed procedures and existing-tool controls require team approval and separate verification.

## Status and scope
No supported software release or operational service exists. This policy governs the coordination repository and use of existing tools, not a claim of implemented protections or an ACC application.

## Reporting
Do not file public issues containing vulnerabilities, credentials, exploit details or personal data. Use GitHub private vulnerability reporting if the repository has it enabled; otherwise contact an authorized project maintainer privately through an agreed channel. A dedicated reporting contact, response targets and disclosure process must be approved by maintainers. Do not test against another developer's systems without permission.

## Data and access
Keep private game data, personal conversations, machine details and credentials out of the public repository. Use individual identities, least privilege, scoped tokens and approved secret storage. Classify data before sharing with AI providers; never send restricted data without authorization. Review tool origin, model routing (no Gemini), licenses and dependencies.

## Proposed controls
Human review for destructive/sensitive actions; approved write roots; path validation; audit trails without secrets; dependency and prompt-injection review; secure backup; protected main and reviewed documentation changes before routine collaboration. Branch protection and CI are not configured by this document.

## Incident handling
Stop affected operation, preserve relevant evidence privately, notify maintainers, revoke/rotate compromised credentials through authorized channels, assess exposure, recover from trusted state, document lessons and verify fixes. Never claim remediation without evidence.

## Repository protection checkpoint
[Read-only protection review](docs/governance/REPOSITORY_PROTECTION_REVIEW.md): main protection disabled, ruleset query including parents empty, effective branch rules endpoint inaccessible. Proposed controls are not active. Separate approval required before settings changes. Treat Unreal MCP as experimental and unauthenticated; Blender code execution remains HOLD pending full review and isolation. Desktop local MCP transport does not itself enforce editor-side safety.

## Repository-only scope (v0.3.0)
Existing platform permissions and human review, not new ACC security software, are relevant controls. No custom dashboard, application, database, service or connector planned. No security settings changed.
