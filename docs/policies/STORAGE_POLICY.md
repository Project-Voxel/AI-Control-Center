# Storage Policy

**Baseline:** concept v0.2.3 | **Document revision:** 1.0-draft | **Date:** 2026-12-14

Repository coordination documentation. Proposed procedures and existing-tool controls require team approval and separate verification.

## Proposed storage classification
| Data | Intended location | Rule |
|---|---|---|
| Public documentation and approved code | GitHub | Reviewed commits |
| Confidential game source and assets | Restricted authoritative store | Access and license review |
| Unreal .uasset/.umap, Blender .blend, source art | Approved binary asset store | Version and locking strategy |
| Local workspace | Each developer's SSD | Configurable root, never authoritative alone |
| Cache, Intermediate, generated builds | Local/generated storage | Exclude from routine sync unless explicitly required |
| Secrets and credentials | Approved secret storage | Never in source control or shared logs |
| Backups | Independent protected destination | Restore verification and retention policy |

## Example layout (not configured)
A logical workspace root may contain AI-Control-Center, Game-Projects, Blender-Projects, Shared-Assets, Exports, Builds, Cache and Logs. Keep actual drive letters and user paths private; use project-relative paths and validated root mapping. Do not create folders or access SSDs during concept phase.

## Operational rules
Record authoritative location per asset class, owner, version, checksum where appropriate and backup coverage. Check available disk space before transfer; reject path traversal and unintended symlink escapes. Do not overwrite or delete by default. Local replication is not a backup. Define retention, encryption, recovery point and recovery time targets with the team; no values are approved yet.

## Acceptance
Two different workspace roots, missing drive, insufficient disk, interrupted copy, checksum mismatch and independent restore must be tested before operational qualification. See [Synchronization](../specifications/SYNCHRONIZATION_SPEC.md).

## Repository-only scope (v0.3.0)
The ACC SSD directory, if used, is a checkout of Markdown coordination documentation, not an application installation. Actual game files and private task records stay in approved restricted storage. No custom synchronization service planned; assess existing tools and human procedures.
