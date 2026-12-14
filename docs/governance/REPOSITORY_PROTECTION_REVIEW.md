# Repository Protection Review — AUD-005

**Revision:** 1.0 | **Date:** 2026-12-14 | **Concept baseline:** v0.2.3

Documentation and planning only. No software or security settings changed. Proposed responsibilities and controls require team approval.

## Observed state (read-only)
Target: Project-Voxel/AI-Control-Center, public, default branch main. Baseline commit: f90428995ff245df7bd988a26d9c34c3e6b93bd92b17cb33855b4efb8d40b5ec.
- GET branch metadata: protected=false, protection.enabled=false, status check enforcement off, no required contexts.
- GET repository rulesets with includes_parents=true: empty array.
- GET effective rules for main: connector rejected the endpoint; independent effective-rule enumeration is BLOCKED. Do not claim comprehensive organization-level security coverage.
- Repository metadata allows merge commits, squash and rebase. No workflow files in current tree.
- No settings, rulesets, permissions, workflows or repository visibility changed. Secret scanning, push protection, team membership, MFA, organization plan and private vulnerability reporting were not verified.

## Options and proposed configuration
GitHub documents branch rulesets and classic protected branches for public repositories, including GitHub Free organizations [S35–S37]. Prefer one clearly documented branch ruleset targeting main, or classic protection if the team chooses. Rulesets can layer; avoid conflicting rules. Do not enable both blindly.

| Control | Recommendation (not applied) | Dependency / risk |
|---|---|---|
| Target | main only initially | Check default branch and other applicable rules |
| Pull request requirement | Require PR before merge | Document workflow for both developers and AI-assisted changes |
| Approvals | At least one independent authorized human reviewer | Ensure two eligible people; avoid blocking a single available maintainer indefinitely |
| New commits | Dismiss stale approvals or require independent approval of latest push | Select after workflow review |
| Conversation resolution | Require unresolved review threads addressed | Establish review responsibilities |
| Force pushes / deletion | Block force pushes and restrict deletion | Plan exceptional recovery and authorized administrator procedure |
| Bypass | No routine AI or bot bypass; narrowly scoped emergency maintainer exception only if approved | Avoid lockout; log every exception |
| Required checks | Defer until actual checks exist and have run successfully | No CI currently; premature required checks can block all merges |
| Signed commits | Evaluate later | Verify human/bot signing and merge compatibility first |
| CODEOWNERS | Consider after ownership assignment | No invented identities or premature approval gate |
| Secret scanning / push protection | Review actual eligibility and settings separately | Do not assume enabled; do not modify now |

## Proposed rollout and verification
1. Owners approve target, reviewer availability, merge strategy, bypass and recovery. Confirm organization inheritance and permissions through authorized admin review.
2. Save/read current settings and obtain explicit separate authorization for configuration. Validate policy on an approved disposable repository or safe test branch before main enforcement.
3. After future approval, configure minimum protection and verify PR/review, denial of unapproved updates and blocked destructive branch operations without attempting destructive operations on main. Keep evidence private where necessary.
4. Required checks are optional and only relevant to separately approved existing documentation checks; no ACC build/release CI planned. Do not require nonexistent checks. Review exceptions and access periodically.

Acceptance: RT-T06 and repository owner sign-off; current status OPEN / NOT IMPLEMENTED. Protection review is complete for accessible metadata; effective rules endpoint and organization-wide settings remain unverified. AUD-005 documented, operational remediation OPEN and not authorized.

## Sources
[S35–S37] in [source register](../research/SOURCE_REGISTER.md); [source evidence notes](../research/SOURCE_EVIDENCE_SNAPSHOTS.md). See [requirements matrix](../requirements/REQUIREMENTS_TRACEABILITY_MATRIX.md) and [security policy](../../SECURITY.md).

## Repository-only scope (v0.3.0)
Protection concerns reviewed documentation and coordination records, not an ACC software release. No security settings changed; prior observed metadata is dated evidence, not a fresh full organization audit.
