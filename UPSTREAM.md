# Upstream convergence — DBackup

- **Upstream:** https://github.com/Skyfay/DBackup
- **Maintained downstream:** https://github.com/X1pheR/DBackup
- **Fork baseline:** `v3.4.0`
- **Installed production release:** `v3.4.0-x1pher.12` (verified 2026-12-12; candidate `.13` is not deployed)
- **Candidate source baseline:** downstream `main` at `0b1e5c761ab12292589b99f9a9f16c739f0c031c`
- **Review date:** 2026-12-12

## Machine-readable retained patch inventory

This is a **truthful inventory, not an approved release gate**. Every still-retained distinct logical patch is included, even where upstream explicitly declined its design or has not accepted a contribution. A missing upstream PR or accepted divergence ADR remains a **blocking finding** for real source patches. Temporary release-only packaging is separately recorded with upstream-patch dependencies and an explicit exit condition; it cannot exempt a product change.

<!-- SDLC-UPSTREAM-REGISTER:1 -->
```json
{
  "schema_version": 1,
  "upstream": "Skyfay/DBackup",
  "baseline": "v3.4.0",
  "patches": [
    {
      "id": "DB-P01",
      "kind": "upstream",
      "scope": "SMB recursive destination parent creation within the configured root; explicit mkdir NT_STATUS failure and no failed-folder cache",
      "local_commits": [
        "d4003290",
        "88091b2c75d3f20d873268052f8032ed73e120fb"
      ],
      "checked_on": "2026-12-12",
      "issue": "https://github.com/Skyfay/DBackup/issues/184",
      "pr": "https://github.com/Skyfay/DBackup/pull/249",
      "pr_state": "open"
    },
    {
      "id": "DB-P02",
      "kind": "upstream",
      "scope": "Bounded SFTP source-tree connection reuse, concurrent directory traversal, and failed-client cleanup",
      "local_commits": [
        "8fe545b2"
      ],
      "checked_on": "2026-12-12",
      "issue": "https://github.com/Skyfay/DBackup/issues/186",
      "pr": "https://github.com/Skyfay/DBackup/pull/187",
      "pr_state": "draft"
    },
    {
      "id": "DB-P05",
      "kind": "upstream",
      "scope": "SMB long filenames, raw directory-list parsing, quoting, directory scope and attribute normalization",
      "local_commits": [
        "e33a0962",
        "5d5098b7",
        "125fe9e1",
        "19f35879",
        "7be5ac69",
        "1eccf083"
      ],
      "checked_on": "2026-12-12",
      "issue": "https://github.com/Skyfay/DBackup/issues/182",
      "pr": "https://github.com/Skyfay/DBackup/pull/183",
      "pr_state": "draft"
    },
    {
      "id": "DB-P07",
      "kind": "distribution",
      "scope": "Fork-specific package version and distribution identity, GHCR targets and release workflow behavior",
      "local_commits": [
        "71016ffd",
        "840e5526",
        "90438a74"
      ],
      "checked_on": "2026-12-12",
      "temporary": true,
      "depends_on": [
        "DB-P01",
        "DB-P02",
        "DB-P05",
        "DB-P08",
        "DB-P09",
        "DB-P10"
      ],
      "exit_when": "Remove the X1pheR release workflow, package version suffix and GHCR deployment once all required fixes exist in an immutable official release and representative backup, restore and rollback acceptance plus consumer migration pass."
    },
    {
      "id": "DB-P08",
      "kind": "upstream",
      "scope": "Incremental chain retention protection against deleting a partial FULL/incremental dependency chain",
      "local_commits": [
        "f7a67c91"
      ],
      "checked_on": "2026-12-12",
      "issue": "https://github.com/Skyfay/DBackup/issues/206",
      "pr": "https://github.com/Skyfay/DBackup/pull/208",
      "pr_state": "merged"
    },
    {
      "id": "DB-P09",
      "kind": "upstream",
      "scope": "Null-safe archive listing fallback for jobs with no single source; preserve unknown archive metadata and independent rows",
      "local_commits": [
        "73c64a39a9921bf42a3d21e76a61a230548e6627"
      ],
      "checked_on": "2026-12-12",
      "pr": "https://github.com/Skyfay/DBackup/pull/247",
      "pr_state": "open",
      "issue": "https://github.com/Skyfay/DBackup/issues/248"
    },
    {
      "id": "DB-P10",
      "kind": "upstream",
      "scope": "Reliable destination listing evidence: distinguish remote scans from local cache changes, and backport the same-path changed-size recognition already incorporated in upstream dev by 9f39a25fb1bc502aacd88cd6eca69b91a1557f8b (issue #201). The remaining timestamp defect is tracked by issue #250 and PR #251.",
      "local_commits": [
        "d8a07307",
        "a3f66f65",
        "578fdc06"
      ],
      "checked_on": "2026-12-12",
      "issue": "https://github.com/Skyfay/DBackup/issues/250",
      "pr": "https://github.com/Skyfay/DBackup/pull/251",
      "pr_state": "open"
    }
  ]
}
```

## Disposition and release acceptance

| Patch | Current source situation | Required exit before downstream release |
| --- | --- | --- |
| DB-P01 | [Issue #184](https://github.com/Skyfay/DBackup/issues/184) closed completed; prior [PR #185](https://github.com/Skyfay/DBackup/pull/185) closed unmerged because v5.0.0 implements nested creation and leading slash compatibility. Maintainer explicitly requested residual mkdir-status [follow-up #249](https://github.com/Skyfay/DBackup/pull/249), now open. | Real isolated Samba reproduced exit 0 with denied status; exact upstream/downstream methods reject, retry and preserve confirmed cache. Retain downstream containment policy; official migration still requires path compatibility and containment acceptance, not claimed equivalent. |
| DB-P02 | Genuine [issue #186](https://github.com/Skyfay/DBackup/issues/186) / draft [PR #187](https://github.com/Skyfay/DBackup/pull/187) | Keep source-tree connection semantics distinct from transfer multiplexing; validate server-family constraints. |
| **DB-P03 — retired in local candidate** | Removed downstream-only transfer multiplexing and retry behavior; restored exact upstream SFTP transfer-session pooling while preserving DB-P02 source-tree fix. Original [issue #188](https://github.com/Skyfay/DBackup/issues/188) remains history. | 2026-11-10 local rollback focused regression passed **77/77 SFTP tests + ESLint**. No production promotion yet. This retired patch is no longer a retained source divergence. |
| **DB-P04 — retired in local candidate** | Accepted upstream-intended skip of inaccessible child folders (issue [#181](https://github.com/Skyfay/DBackup/issues/181)); root failures still fatal. Full and incremental archives are kept directly inside one directory per chain. | Proportionate composite verification: real Samba 4/4, SMB unit 33/33, actual retention-runner tests 16/16 including inaccessible-chain deletion guard, chain safety 4/4, full-chain recovery 5/5 and scoped ESLint. Inaccessible folders remain invisible to retention until permissions recover; no production deployment and no claim of a single live end-to-end destructive retention run. |
| DB-P05 | Genuine [issue #182](https://github.com/Skyfay/DBackup/issues/182) / draft [PR #183](https://github.com/Skyfay/DBackup/pull/183) | Keep real Samba parser and browse semantics tested; follow upstream feedback. |
| **DB-P06 — retired in local candidate** | Removed separate manual exact-tag recovery dispatch; GitHub Actions native rerun preserves original GITHUB_SHA/GITHUB_REF (GitHub docs). Existing tag-push preflight still rejects mismatched commit and remains part of temporary downstream release integrity. Original upstream [issue #189](https://github.com/Skyfay/DBackup/issues/189) preserved as history. | No custom rerun helper necessary; existing native rerun is supported for up to 30 days after initial workflow run. No runtime or release activation; verify workflow contract before publication. |
| **DB-P07 — temporary distribution** | X1pheR version suffix, exact GHCR tags and release workflow exist only to ship needed upstream-bound patches DB-P01/02/05/08 before an equivalent official release. This is release identity, not intentional product divergence. | Preserve current exact tag/SHA integrity and existing release tests. After upstream releases the needed fixes, verify source, backup/restore, rollback and deployment consumers, then retire fork image/version/workflow. No general patch or product-divergence waiver. |
| DB-P08 | Genuine [issue #206](https://github.com/Skyfay/DBackup/issues/206) / [PR #208](https://github.com/Skyfay/DBackup/pull/208), merged into upstream `dev` on 2026-11-10 | Fork candidate still ships its earlier conservative fail-closed guard (`f7a67c91`); the reworked upstream PR head `0bf62a167e2448ca7a6e9bc4d60430a80b07a5bd` passed full `pnpm validate`. No suitable official release or 3.4.x backport is verified. The newer folder-scoped implementation is **not** part of this candidate; downstream release requires its own backup/restore acceptance. |

| DB-P09 | [Issue #248](https://github.com/Skyfay/DBackup/issues/248) and [PR #247](https://github.com/Skyfay/DBackup/pull/247), open. Null-safe fallback preserves listing and marks unknown source metadata without claiming integrity. | Exact source regression and hosted CI; verify actual live inventory on both destinations after accepted release. |

### DB-P04 isolated acceptance checkpoint — 2026-11-10

A synthetic Samba 4.23.10 share was isolated on an internal Docker network with no published ports, no production mounts and no persistent test data. Running the candidate adapter source via an isolated DBackup Node/SMB-capable image, four actual protocol integration tests passed: inaccessible child subtree omitted while healthy siblings remained visible, missing root share refused, readable file recovered, and synthetic archive bytes round-tripped through upload/download. The denied fixture file remained intact, with no residual uploaded archive. The integration fixture is explicitly limited to the disposable test-server hostname, never a configured production share. Separate standard Node test processes passed **33 SMB unit tests**, **4 incremental-chain retention safety tests** and scoped ESLint. The application-runtime image is suitable for live SMB integration, while unit test mocks require the standard Node test runtime; combined/mismatched runtime failures are not evidence of a functional regression.

**Accepted local-only disposition (2026-11-10):** The scanner intentionally omits inaccessible child folders without an inventory warning. DBackup stores each incremental chain's archives directly within one chain folder, so an unreadable child folder omits that whole chain. The real Samba integration passed 4/4; the actual stepRetention runner regression (16/16 suite) confirmed only listed, complete old chain members are deleted while the unlisted inaccessible chain and the retained current chain are untouched; existing chain-recovery tests passed 5/5 and fail-closed chain checks 4/4. This is **composed targeted acceptance**, not a claim that an entire destructive backup-and-retention workload ran against a Samba share. The limitation is temporary retention undercount while a folder is inaccessible, not permission to delete its hidden contents. DB-P04 is retired only in this local candidate. No GitHub publication, image change, production activation or shortened retention is authorized by this checkpoint.

**Safety boundary:** The downstream release remains blocked until `sdlc-conformance.py --downstream-repo` returns **zero** findings and the fork's canonical CI/release and actual restore acceptance pass. Do **not** promote upstream 4.x automatically; its database migration is a separate operator-approved event. Do not create new fake upstream PRs, disable the checker or switch to a destructive short retention policy merely to clear the existing assurance alert.

The [DBackup Reach Task](https://reach.hypershell.eu/tasks/task-20261108T015057701546Z-df23a707e441) owns current next actions and verification receipts. This document records source provenance, not volatile runtime health.

### DB-P10 — inventory evidence

Upstream [#201](https://github.com/Skyfay/DBackup/issues/201) is closed with native overwrite recognition in [9f39a25f](https://github.com/Skyfay/DBackup/commit/9f39a25fb1bc502aacd88cd6eca69b91a1557f8b); do not duplicate that implementation on current dev. The v3 backport updates listed size and clears a previous positive integrity result on size change while retaining negative evidence. Adapter mtimes may be synthetic; they are not proof of content change. The remaining false freshness defect has [issue #250](https://github.com/Skyfay/DBackup/issues/250) and [PR #251](https://github.com/Skyfay/DBackup/pull/251); the native dev candidate preserves listedAt across local writes and passed both focused listing suites (19 tests). The v3 cache has an optional scannedAt marker, invalidated on local edits, to distinguish a complete remote scan from a mixed local snapshot; no schema migration, new scheduler or automatic integrity read. The exact deployed official release and equivalent behavior remain to be verified before retirement.
