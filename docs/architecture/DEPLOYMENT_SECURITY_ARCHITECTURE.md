# Deployment and Trust Boundary Architecture

**Revision:** 1.0-draft | **Date:** 2026-12-14 | **Concept:** v0.2.3 | **State:** DESIGNED / approval OPEN / NOT IMPLEMENTED / NOT TESTED

Design only. No configuration, code, infrastructure, provider connection or security setting changes authorized. Gemini excluded. Starting checkpoint: 0630bd8d863c1b25d58434780b00c46d446b77c878a6d6b9137cf6d66fe4d2fb.

## Trust zones
| Zone | Data / identity | Default access |
|---|---|---|
| Z1 Public GitHub | Reviewed public documentation | No secrets, production assets or private records |
| Z2 Private coordination store (candidate) | Shared task metadata, approvals and sanitized evidence | Authenticated project roles; provider access not implicit |
| Z3 Developer PC workspace | Local source, SSD mapping, account and editor | Individual identity; approved roots; no other PC access |
| Z4 Isolated editor test environment | Synthetic assets and reviewed client/server versions | Low privilege, local-only endpoints, approved egress; no host production mounts |
| Z5 External provider | Minimal approved context and output | Explicit provider identity, terms, classification, authorized account |
| Z6 Backup/asset authority (candidate) | Versioned protected assets and recovery copies | Separate access and retention; not raw MCP traffic |

No chosen service, OS sandbox, database, network or identity provider. No new security layer is assumed implemented. Prefer existing platform enforcement and native APIs; add only proven necessary mediation.

## Proposed authorization policy
Owner approves scope, costs, provider and data policy; maintainer reviews Git changes; developer owns assigned task/workspace; artist owns assigned assets; tester/reviewer validates; viewer read-only. Proposed roles, no people assigned. AI acts under a human principal with narrower privileges, never owns approvals. Deny by default unknown project/device, expired grant, unapproved operation/data/recipient, or excluded provider. Approval binds task revision, exact resource/operation, expiry and target instance; changing scope requires new approval. Revocation blocks new calls; stop/reconcile in-flight writes. Never assume a UI prompt enforces editor-side policy.

## Enforcement points
At coordinator: identity, project membership, revision, permission and approval. At local execution boundary: process identity, allowed workspace and effective tool/argument scope, lock, instance, network and secret isolation. At asset/version store: authoritative revision/lock and reviewed publish. At external provider: only approved recipient and minimal classified context; actual vendor retention/terms and egress must be reviewed. Native Unreal MCP has no authentication and is experimental [S01]; generic dispatcher can access underlying tools by arguments. Loopback and client-side allowlist alone do not prove safety. If effective operation-level boundary cannot be demonstrated, do not enable automated editor mutation; manual workflow remains. Blender code execution not constrained by upstream weak sandbox [S29]; B-G0 BLOCKED, production/execution HOLD. No raw editor endpoint exposed across LAN, WSL/VM, cloud or public Internet.

## Secrets, logging, privacy
Per-user provider authentication, protected credential store, no shared tokens or secret sync. Do not require reading private conversations or account history. Store minimal private session reference only when needed; no secret values in command args, public logs or templates. Redact asset paths, screenshots, prompts and metadata before evidence publication. Maintain append-only logical event record with access control and retention; do not claim cryptographic tamper resistance without proof. User-approved external disclosure and model route; local MCP does not imply offline inference. Threats: prompt injection, generic dispatch, compromised local process, stale locks, wrong project, credential theft, supply chain, unknown model fallback and data leakage. See [risk register](../research/INTEGRATION_RISKS.md).

## Operational sequencing and recovery
First manual task coordination; later isolated read-only proof; then independently reviewed reversible writes; then two-PC synchronization and backup restore; production only after explicit authorization. Stop on unauthorized effect or uncertain state, isolate affected process, preserve private evidence, restore from approved baseline, review and reauthorize. No automatic failover to a different AI vendor or editor. Repository protection remains OPEN; [review](../governance/REPOSITORY_PROTECTION_REVIEW.md) is not applied. Public/private repository choice for actual game remains OPEN.
