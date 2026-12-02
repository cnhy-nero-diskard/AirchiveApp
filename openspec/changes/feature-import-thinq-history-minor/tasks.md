# Tasks

## 1. Parse and review the export

- [ ] 1.1 Implement the shared ThinQ CSV parser and check preview counts with synthetic files that include explicit zero, missing tooltips, no-history days, and the 23:00 to midnight interval.
- [ ] 1.2 Test rejection of malformed files, duplicate or missing hour rows, inconsistent totals, and current or future Manila dates. Check the rounding boundary and verify a flagged discrepancy preserves the reported total.

## 2. Store owner-local history

- [ ] 2.1 Add the archive table, history projection, and forward Room migration. Run the host and Android schema migration tests to verify existing collector rows and sync state survive an upgrade.
- [ ] 2.2 Commit imports under the existing owner and sync serialization. Verify atomic writes, replacement by date, partition isolation, offline reopen, and archive removal on cache clear or owner transition with synthetic data.

## 3. Add the Android import action

- [ ] 3.1 Connect the document picker to Settings, validate before showing the preview, and save after confirmation. Verify cancel, unreadable files, and invalid files leave the saved archive intact and allow another selection.
- [ ] 3.2 Explain same-date replacement in the preview and archive removal in relevant account and cache confirmations. Verify those messages with a populated local archive.

## 4. Integrate the archive into Energy

- [ ] 4.1 Add direct date selection and the labeled archive Day view. Verify reported totals, gaps, zero values, hourly selection, and discrepancy notices against the shared presentation returned for a Manila day.
- [ ] 4.2 Add the archived daily measure to Week and Month. Verify fallback when a usable finalized collector total is unavailable, precedence when both totals exist, and unchanged sampled coverage counts.

## 5. Verify the import through the app

- [ ] 5.1 Run the shared host suite, assemble the Android debug build, and run lint.
- [ ] 5.2 On the repository's test emulator, select and confirm a synthetic CSV in Settings and check Day, Week, and Month in Energy. Exercise a synthetic export with about 10,000 hourly rows and verify the preview counts and date navigation.
