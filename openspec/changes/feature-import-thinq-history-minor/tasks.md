# Tasks

## 1. Parse and review the export

- [ ] 1.1 Implement the shared ThinQ CSV parser and check separate preview counts for incomplete-coverage differences and inconsistencies with synthetic files that include explicit zero, missing tooltips, no-history days, and the 23:00 to midnight interval.
- [ ] 1.2 Test rejection of malformed files, duplicate or missing hour rows, inconsistent totals, and current or future Manila dates. Cover complete and incomplete days with both difference directions, explicit-zero readings, equality at the rounding allowance and the first representable input beyond it; verify the signed difference, classification, and preservation of reported values.

## 2. Store owner-local history

- [ ] 2.1 Add the archive table, history projection, and forward Room migration. Run the host and Android schema migration tests to verify existing collector rows and sync state survive an upgrade.
- [ ] 2.2 Commit imports under the owner/session and history serialization. Verify atomic replacement by date, partition isolation, offline reopen, removal on clear/owner transition, and token revalidation immediately before commit; test clear-first rejection and import-first-then-clear removal.
- [ ] 2.3 Extend shared history-sync presentation tests so archive-only history counts as locally available with null sync metadata; verify offline and denied states preserve local availability, distinguish remote status, keep retry, and invent no successful-sync age.

## 3. Add the Android import action

- [ ] 3.1 Connect the document picker to Settings, validate before showing the preview, and save after confirmation. Verify cancel, unreadable files, and invalid files leave the saved archive intact and allow another selection.
- [ ] 3.2 Explain same-date replacement in the preview and archive removal in relevant account and cache confirmations. Verify those messages with a populated local archive.
- [ ] 3.3 Exercise invalidation at picker return, during parse, at preview, and on confirmation for same-UID reauthentication, A→B→A, and successful clear; verify invalidated work makes no write and no stale success report.

## 4. Integrate the archive into Energy

- [ ] 4.1 Add direct date selection and the labeled archive Day view. Verify the primary card and chart for archive-only zero, overlapping collector and ThinQ readings, and `no_history` with collector observations; cover gaps, hourly selection, accessible incomplete-coverage and inconsistency notices with signed differences, while preserving collector quality evidence and keeping the sources unspliced.
- [ ] 4.2 Add reported daily measures to Week and Month. Verify the primary card and chart use one selected total per closed date, collector-over-archive precedence, archive fallback, source composition, reported/missing-date counts, and sampled subtotal/coverage/freshness kept separate.
- [ ] 4.3 Verify an older imported date absent from the bounded finalized-total cache uses labeled archive fallback; then add a usable local finalized total and invalid, unfinalized, and unknown-unit totals, confirming the measure updates only for the usable total without deleting or double-counting the archive.

## 5. Verify the import through the app

- [ ] 5.1 Run the shared host suite, assemble the Android debug build, and run lint.
- [ ] 5.2 On the repository's test emulator, select and confirm a synthetic CSV in Settings and check Day, Week, and Month in Energy. Exercise a synthetic export with about 10,000 hourly rows and verify the preview counts and date navigation.
- [ ] 5.3 Add app-level acceptance for archive-only history after restart with null sync metadata and offline or denied remote access; verify Home and Settings show local availability separately, retain retry/access recovery, and invent no sync timestamp, collector freshness, or remote query coverage.
