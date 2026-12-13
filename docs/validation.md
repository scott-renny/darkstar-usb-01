# Validation and acceptance

Date: 2026-10-13. Installed project USB and public source are distinct: the public serial is redacted and requires configuration before live use.

| Evidence | Result | Scope |
| --- | --- | --- |
| Functional deployment | 257 files matched SHA256 | Actual USB content |
| Original collector backups | 11 verified | Actual USB rollback |
| Pre-branding integrity | 552 assets passed | Includes seven ISO hashes; not boot execution |
| Branding deployment | 5 files and 4 backups verified | Actual USB content |
| Installers | Success and injected rollback passed | Disposable files with mock storage identity |
| Console navigation | 12 paths passed | Back/exit/category routes, no tool actions |
| Centering | 60/70/100/140 columns passed | Arithmetic plus user-confirmed terminal appearance |
| Playbook | Search/branch/copy/navigation simulation passed | Simulated DOM; user-reviewed appearance |

Raw device journals, identifiers and diagnostic output are not published. The repository tests exercise disposable files and report failures explicitly.

## Still requiring representative execution

- Seven Ventoy boot entries, firmware compatibility, storage/network access and exit behavior.
- Actual offline repair, imaging/restore, file/USMT migration on disposable targets and separate backup storage.
- Administrator-only checks, GUI tools, enterprise infrastructure and commercial-use entitlements.
- PowerShell 5.1 runtime compatibility is not established by PowerShell 7 syntax checks.

Collection success does not certify health/security. Matching local hashes does not prove publisher authenticity where provenance is unverified. Windows and Memtest media have documented provenance limits. No target repair was run merely to improve a status label.

## December 13, 2026 — repository review

Static review of the core identity, cleanup, migration, repair and collector paths confirmed existing safeguards, not runtime effectiveness. Current text files were screened for common AWS access-key, GitHub classic token and private-key header patterns; no matches. Three PNG assets were not inspected for embedded data. Relative Markdown targets were checked in documentation; external URLs, HTML navigation, anchors and Git history were not exhaustively checked.

### Open findings

| ID | Finding | Required disposition |
|---|---|---|
| USB01-AUD-01 | Migration checks source attributes, disk separation and capacity before confirmation, but does not repeat all checks immediately before copy. | Revalidate source tree, disk identity and capacity; test changed-device and changed-source fixtures on disposable Windows systems before release. |
| USB01-AUD-02 | Repair, migration and collector paths can finalize a report manifest even when the underlying operation fails. Completed denotes report lifecycle, not successful operation. | Preserve native outcomes, distinguish failure/partial results, review retention behavior and test failure paths before changing manifest semantics. |
| USB01-AUD-03 | Windows PowerShell 5.1 runtime and representative physical boot/restore remain unverified. | Execute on authorized disposable Windows targets and physical media when available. |

No runtime source or installed USB was changed during this review. Existing device guards and release identifiers remain intact.
