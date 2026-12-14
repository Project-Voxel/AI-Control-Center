# AI Integration Risk Register v1.0

Date: 2026-12-14. All controls proposed, none implemented. Severity is a preliminary design estimate. See [source register](SOURCE_REGISTER.md).

| ID | Severity | Risk | Proposed gate / mitigation |
|---|---|---|---|
| AI-R01 | Critical | Unreal MCP local endpoint lacks own authentication [S01] | Loopback only; trusted local processes; narrow toolsets; no remote forwarding without enforced access control |
| AI-R02 | Critical | Blender Lab executes unrestricted Python [S04,S07] | HOLD production; isolate disposable VM/account, no secrets/production mounts, restrict network; review source and prove containment |
| AI-R03 | High | Prompt injection via tools, assets or docs | Treat tool output as data; allowlisted operations, approval, validation and constrained scopes |
| AI-R04 | High | Unapproved provider or Gemini fallback | Explicit route allowlist; verify backend/provider identity; fail closed if unknown |
| AI-R05 | High | Cross-developer access or conflicting edits | Individual identities, least privilege, ownership and binary locking; audit and preserve conflicts |
| AI-R06 | High | Experimental UE tools and version drift | Pin exact versions; disposable project; revalidate tool schemas, rollback and compatibility |
| AI-R07 | High | Private project content sent to external provider | Data classification, approved context and retention review; no secrets or proprietary assets in public repo |
| AI-R08 | Medium | Account/billing/terms mismatch | Verify entitlements and API terms; individual credentials, explicit cost caps; no purchases now |
| AI-R09 | High | Cloud client cannot access local editor; unsafe tunnel | Keep local-first; approved authenticated gateway only if necessary; verify secure tunnel eligibility |
| AI-R10 | High | MCP version/transport mismatch or unsupported capability | Negotiate actual client/server support; deny unsupported actions; no assumption of uniform implementation |
| AI-R11 | High | Parallel calls, stale state, partial editor write | Serialize per editor; validate baseline; reversible test changes; audit partial failure |
| AI-R12 | Medium | AI generated asset/code rights and quality | Provenance, license and independent review before importing/distributing |
| AI-R13 | Medium | Inaccessible Blender full source and uncertain version | Obtain full official material, pin add-on revision and inspect code before any test |
| AI-R14 | Medium | Obsolete Codex MCP server interface | Use current documented SDK/app server if needed; avoid removed CLI server command |

## Stop conditions
Unknown provider routing, untrusted executable/add-on, exposed unauthenticated endpoint, unapproved outbound data, insufficient permissions, unexpected writes or unresolved binary conflict: stop affected operation, preserve evidence and report BLOCKED. No production authorization follows from a documentation PASS.
