# Upstream convergence — DBackup

- Official base: `v5.1.0`, `97d4650a088f65e0f5e4e96531d8a9d291e18ad7`.
- Production remains `v3.4.0-x1pher.13`; candidate `v5.1.0-x1pher.1` is not deployed.
- Operator approved major migration Dec 17. Exact official image migrated a private copy successfully (28 migrations, all job/adapter/retention/history row counts preserved). No production migration yet.
- Seven still-open upstream PRs reapplied as exact diffs on identical affected-file bases. DB-P08 is superseded by official folder-level chain safety (#208); local unshipped DB-P11 superseded by official bounded sidecar reads. Full candidate tests, artifact, existing assurance compatibility and production acceptance remain required.

<!-- SDLC-UPSTREAM-REGISTER:1 -->
```json
{
  "schema_version": 1,
  "upstream": "Skyfay/DBackup",
  "baseline": "v5.1.0",
  "patches": [
    {
      "id": "DB-P01",
      "kind": "upstream",
      "scope": "SMB recursive destination parent creation within the configured root; explicit mkdir NT_STATUS failure and no failed-folder cache",
      "local_commits": [
        "997a5ac8e454fc52dddcb74a76fb5f7413a58730"
      ],
      "checked_on": "2026-12-17",
      "issue": "https://github.com/Skyfay/DBackup/issues/184",
      "pr": "https://github.com/Skyfay/DBackup/pull/249",
      "pr_state": "open"
    },
    {
      "id": "DB-P02",
      "kind": "upstream",
      "scope": "Bounded SFTP source-tree connection reuse, concurrent directory traversal, and failed-client cleanup",
      "local_commits": [
        "4781993f72b6f84df6bbb6b7f379e17f7a822f46"
      ],
      "checked_on": "2026-12-17",
      "issue": "https://github.com/Skyfay/DBackup/issues/186",
      "pr": "https://github.com/Skyfay/DBackup/pull/187",
      "pr_state": "draft"
    },
    {
      "id": "DB-P05",
      "kind": "upstream",
      "scope": "SMB long filenames, raw directory-list parsing, quoting, directory scope and attribute normalization",
      "local_commits": [
        "3e0f10b62b193f2958e4c6a1906faf7162ad2510"
      ],
      "checked_on": "2026-12-17",
      "issue": "https://github.com/Skyfay/DBackup/issues/182",
      "pr": "https://github.com/Skyfay/DBackup/pull/183",
      "pr_state": "draft"
    },
    {
      "id": "DB-P07",
      "kind": "distribution",
      "scope": "Fork-specific package version and distribution identity, GHCR targets and release workflow behavior",
      "local_commits": [
        "33f351e399d7d9797a10ba2f7acd817d8cd1b711"
      ],
      "checked_on": "2026-12-17",
      "temporary": true,
      "depends_on": [
        "DB-P01",
        "DB-P02",
        "DB-P05",
        "DB-P09",
        "DB-P10",
        "DB-P12",
        "DB-P13"
      ],
      "exit_when": "Remove the X1pheR release workflow, package version suffix and GHCR deployment once all required fixes exist in an immutable official release and representative backup, restore and rollback acceptance plus consumer migration pass."
    },
    {
      "id": "DB-P09",
      "kind": "upstream",
      "scope": "Null-safe archive listing fallback for jobs with no single source; preserve unknown archive metadata and independent rows",
      "local_commits": [
        "27ef2cea3507583b8d5dc67818b75a6ffc7bb914"
      ],
      "checked_on": "2026-12-17",
      "pr": "https://github.com/Skyfay/DBackup/pull/247",
      "pr_state": "open",
      "issue": "https://github.com/Skyfay/DBackup/issues/248"
    },
    {
      "id": "DB-P10",
      "kind": "upstream",
      "scope": "Preserve remote listing freshness (#251) and the existing downstream scannedAt scan-start contract for archive assurance; local edits invalidate the marker. Same-path overwrite detection is native in v5.1.0.",
      "local_commits": [
        "7bc5ab0f0c0ba747495de9e5131d2fffab22148b",
        "dff48e1d86e8385360f0b4bf0913adb53fe94a3b"
      ],
      "checked_on": "2026-12-17",
      "issue": "https://github.com/Skyfay/DBackup/issues/250",
      "pr": "https://github.com/Skyfay/DBackup/pull/251",
      "pr_state": "open"
    },
    {
      "id": "DB-P12",
      "kind": "upstream",
      "scope": "Restore supported older database copies without later disposable cache tables",
      "local_commits": [
        "0bdaa980b5cb2357cae00081fc501b9df1d086b0"
      ],
      "checked_on": "2026-12-17",
      "issue": "https://github.com/Skyfay/DBackup/issues/254",
      "pr": "https://github.com/Skyfay/DBackup/pull/256",
      "pr_state": "draft"
    },
    {
      "id": "DB-P13",
      "kind": "upstream",
      "scope": "Hold existing database maintenance admission through configuration restore restart, including in-flight execution claims and config backup",
      "local_commits": [
        "23c57987bf251bf1cff8ba1e45fc50373e35f304",
        "dc2d04879a7d114323fc7e7458611916f8285343"
      ],
      "checked_on": "2026-12-17",
      "issue": "https://github.com/Skyfay/DBackup/issues/255",
      "pr": "https://github.com/Skyfay/DBackup/pull/257",
      "pr_state": "draft"
    }
  ]
}
```

Retain temporary distribution only until official equivalence and accepted backup/recovery/rollback and consumer migration. No policy change. The existing assurance reader must explicitly accept the new cache v7 with actual scannedAt evidence; never infer a scan from cache modification time.
