# AI Integration Specification

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Design and planning only. Proposed controls are not implemented or verified. Team approval is required before implementation.

## Candidate matrix
| Integration | State | Boundary |
|---|---|---|
| Unreal native AI / Assistant | Intended; UE 5.9 documentary evidence | Use selected engine's documented capability where suitable |
| Unreal MCP | Official UE 5.9 documented; entire feature Experimental; NOT TESTED | Local unauthenticated endpoint; version and scope validation required |
| Blender native AI / add-ons / MCP | Lab MCP Released; conditional, INDEX evidence | Minimum Blender 5.1; separate components; execution HOLD pending exact release and containment |
| ChatGPT Desktop local MCP | Documented candidate; NOT TESTED | STDIO/Streamable HTTP; shared Codex config; confirm local execution and eligibility |
| ChatGPT Web / Work Cloud | Documented candidate; NOT TESTED | Remote plugins/tunnel or supported local computer access; verify exact surface and policy |
| OpenAI API / Codex | Candidate | Separate API access/billing where applicable; confirm terms, permissions, costs |
| Anthropic / Claude / Claude Code | Candidate | Same validation |
| Local AI | Optional | Assess hardware, security, model licenses and quality |
| Gemini | Excluded | No model, route, fallback or indirect integration |

MCP is a protocol, not a model or proof of editor capability. A product name does not establish access to a service. Vendor details are deliberately not asserted without current version-specific evidence.

## Logical adapter contract
Capability declaration: provider/tool ID, version, supported operations, data classes, read/write scope, side effects, prerequisites, availability, provenance and approval policy. Request: task ID, project ID, actor, approved scope, context references and expected result. Result: status, output references, proposed changes, errors, model/tool version and audit correlation ID. Secrets must never appear in these records.

## Execution flow
Discover approved capability; classify task and data; check actor and scope; select permitted route; present a change proposal for sensitive writes; execute only with approval; validate output; record result. No automatic fallback across providers without equivalent authorization. Treat generated code, assets and tool responses as untrusted until reviewed. Prefer existing native functionality; do not duplicate it without a documented reason.

## Failure and validation
Unsupported version, unavailable API, denied scope, timeout, malformed output and prompt-injection attempts must fail safely. Verify read-only operation before any write, isolated sandbox before production, then reversible edits and independent review. Planned tests: capability registry accuracy; no Gemini fallback; denied write; malformed response; context isolation; native editor proof; rollback; cost limits. Record official sources and evidence in future compatibility records.

## Research checkpoint
See [feasibility report](../research/AI_FEASIBILITY_REPORT.md), [source register](../research/SOURCE_REGISTER.md), [risks](../research/INTEGRATION_RISKS.md) and [validation plan](../testing/AI_INTEGRATION_VALIDATION_PLAN.md). All integrations remain unapproved and NOT TESTED. Blender Lab full-source prerequisite remains BLOCKED, runtime NOT TESTED and execution/production HOLD; no direct or indirect Gemini routing permitted. Prefer native editor integration and local agents; do not expose unauthenticated endpoints. Account/plan eligibility and exact installed versions remain unverified.

## Blender follow-up
[Extended research](../research/BLENDER_LAB_MCP_RESEARCH.md) and [safety plan](../testing/BLENDER_MCP_SAFETY_PLAN.md) establish proposed qualification gates. Do not treat the upstream weak sandbox as a security boundary or expose the bridge remotely. No install or connection approved. Exact package versions and actual client compatibility remain OPEN.

## Audit integration boundary
Treat Unreal MCP as Experimental overall. ChatGPT Desktop may use local MCP; Web does not inherit local configuration and hosted Work has separate execution/permissions. No client-side approval substitutes for server-side authorization or OS isolation. No local or remote route is authorized by this specification. See [AI feasibility](../research/AI_FEASIBILITY_REPORT.md), [source evidence](../research/SOURCE_EVIDENCE_SNAPSHOTS.md) and [RT-T03](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md). Verify unknown provider routes fail closed; Gemini remains excluded.

## Desktop detailed research boundary
See [Desktop research](../research/CHATGPT_DESKTOP_MCP_RESEARCH.md) and [RT-T03 subplan](../testing/CHATGPT_DESKTOP_MCP_VALIDATION_PLAN.md). Local transport does not establish compatibility, offline inference or security. Verify actual Desktop/Classic, mode, executor, account and exact versions. Unreal HTTP and Blender STDIO are candidate transports; never expose raw editor endpoints or enable generic dispatch/arbitrary Python in read-only scope without an independently proven operation-level boundary. Conflicting Unreal auto-start documentation requires actual version inspection. Blender source BLOCKED; execution HOLD. No connection or config created.

## Coordination design refinement
[Existing client architecture](../architecture/CLIENT_COORDINATION_ARCHITECTURE.md) defines manual handoff L0, conditional SDK L1, optional app-server L2 and gap-driven mediation L3. No arbitrary existing chat control or consumer token reuse. [Contracts](COORDINATION_CONTRACTS.md) and [trust boundaries](../architecture/DEPLOYMENT_SECURITY_ARCHITECTURE.md) are proposals; actual execution enforcement and approvals required. All integration states unchanged.
