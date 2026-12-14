# Synchronization Specification

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Design and planning only. Proposed controls are not implemented or verified. Team approval is required before implementation.

## Options (decision pending)
| Candidate | Strength | Evaluate |
|---|---|---|
| Git + Git LFS | Familiar code and binary versioning | Hosting quotas, LFS locking support/enforcement, transfer size |
| Perforce | Game-oriented centralized binary workflow | Hosting, licensing, availability, administration |
| Separate controlled asset store + Git | Separates large assets from code | Manifest consistency, access, locking, backup and recovery |

No selected solution, service subscription or live connection. Avoid automatic peer-to-peer folder mirroring of live Unreal projects as a default.

## Proposed transaction
1. Resolve approved source, target, version, ownership and lock state.
2. Generate a transfer manifest (relative path, expected size, content hash, source version).
3. Check permissions, paths, available space and destination baseline.
4. Stage files in a temporary location; verify bytes and hashes.
5. Publish only verified files, using safe replacement semantics where supported; record partial failure if atomic publish is unavailable.
6. Update version metadata only after success; release locks according to policy.
7. Preserve conflict copies and previous valid state; record result and recovery steps.

## Conflict and offline rules
Non-mergeable binary files need ownership or enforced locks; text merges require review. Reject stale baselines and concurrent writes. Offline edits must be reconciled before publication. No last-writer-wins and no automatic deletion propagation. Bounded retries and explicit cancellation; no hidden success.

## Acceptance scenarios
Two machines with different roots; new file; modified text; locked binary; stale version; interrupted transfer; corrupted bytes; missing disk; offline edits; conflict preservation; permission denied; restore from backup. Define throughput and retention targets after representative asset inventory.
