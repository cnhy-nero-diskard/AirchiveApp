# Telemetry Sync Spec Delta

## ADDED Requirements

### Requirement: ThinQ history CSVs are validated before import
Airchive SHALL validate the full CSV before offering to save it. Every included date SHALL be a closed Asia/Manila day with exactly one row per local hour. Each date SHALL have one consistent reported daily total or an explicit no-history status. Energy fields SHALL use nonnegative kWh with up to two decimal places.

#### Scenario: Supported chart export
- **WHEN** a UTF-8 file starts with the header `local_date,start_local,end_local,hour_kwh,day_kwh,status` and contains valid ThinQ history rows
- **THEN** the app SHALL read the ISO local date and the one-hour boundaries, including the 23:00 interval ending at the next midnight
- **AND** the app SHALL retain a numeric hourly value for `read`, an unavailable hour with a reported daily total for `missing_tooltip`, and an unavailable hour and daily total for `no_history`

#### Scenario: Invalid data
- **WHEN** a file includes a malformed value, unsupported status, inconsistent daily total, duplicate or missing hour row, or current or future day
- **THEN** the app SHALL reject the file as a unit and identify the row or date when available

### Requirement: ThinQ daily and hourly energy is reconciled without inventing readings
Reconciliation SHALL use integer Wh and the signed difference reported daily Wh minus the sum of readable hourly Wh, with an allowance of 5 Wh per readable hour plus 5 Wh for the daily total; a difference equal to the allowance SHALL be within display rounding. The app SHALL preserve both measures and SHALL NOT allocate a difference to unread hours.

#### Scenario: Higher reported total with unread hours
- **WHEN** the reported daily total exceeds the readable-hour sum by more than the rounding allowance and at least one hour is unread
- **THEN** the app SHALL classify the date as incomplete coverage, not an inconsistency, because unread hours may account for the difference
- **AND** it SHALL preserve the reported total, readable-hour sum, and signed difference without allocating the difference to unread hours

#### Scenario: Hourly readings are inconsistent with the daily total
- **WHEN** the readable-hour sum exceeds the reported daily total by more than the rounding allowance, or all 24 hours are readable and the absolute difference exceeds the allowance in either direction
- **THEN** the app SHALL flag the date as an inconsistency for review and preserve the reported total, readable-hour sum, and signed difference if the owner confirms import

#### Scenario: Difference is within display rounding
- **WHEN** the absolute difference between the readable-hour sum and reported daily total is equal to or less than the rounding allowance
- **THEN** the app SHALL treat the values as within display rounding and SHALL NOT count the date as incomplete-coverage difference or inconsistency

### Requirement: ThinQ history is saved within the current local partition
The app SHALL commit a confirmed import atomically to the local partition for the Firebase project, signed-in owner, and configured AC that started it. Imported records SHALL be stored as their own daily totals and one-hour readings. The import SHALL perform no Firestore writes and SHALL preserve collector observations, finalized totals, stored coverage, and sync markers.

#### Scenario: Re-import archived dates
- **WHEN** the owner confirms a CSV containing a date already in the local archive
- **THEN** the app SHALL replace that date's archived readings as a whole and preserve other dates

#### Scenario: Import fails to commit
- **WHEN** a commit fails
- **THEN** the app SHALL retain the previously saved archive and report the import failure

#### Scenario: Owner changes before commit
- **WHEN** the active owner changes after file selection and before the import is committed
- **THEN** the app SHALL discard the pending import and write none of its readings

#### Scenario: Reopen the same owner's Energy history offline
- **WHEN** the owner opens Energy after an app restart without remote access
- **THEN** saved archive readings for that partition SHALL be available from local storage

#### Scenario: Clear local history or end the owner session
- **WHEN** the owner clears local history, signs out, or switches accounts
- **THEN** the app SHALL remove the imported archive with the affected history partition
- **AND** when imported history exists, the clear or account action SHALL explain archive removal before the owner confirms

### Requirement: Pending imports are fenced to their launch context
The import flow SHALL bind selection, parsing, preview, confirmation, and commit to the exact owner session and local-history state present when file selection starts. Any session transition, including same-UID reauthentication, or a successful clear of that partition SHALL invalidate pending work; invalidated work SHALL NOT write or report success.

#### Scenario: Owner session changes while import is pending
- **WHEN** the owner changes A→B→A, or signs out and reauthenticates as the same UID, while selection, parsing, or preview is in flight
- **THEN** late picker, parse, preview, or confirmation results SHALL be discarded and SHALL NOT write archive data or show import success

#### Scenario: Clear races with import confirmation
- **WHEN** a successful history clear and a confirmed import race for the same partition
- **THEN** if clear completes first, the pending import SHALL be discarded without a write; if import commit completes first, clear SHALL remove that archive before clear completes
- **AND** an invalidated import SHALL NOT report success after invalidation

## MODIFIED Requirements

### Requirement: Cached history remains honest offline
The app SHALL present cached collector or imported ThinQ history without network access, distinguish local import availability from remote collector-sync status, show the time and outcome of the last successful refresh only when one exists, and distinguish missing or null energy intervals from measured zero. Cache contents SHALL be scoped to the signed-in owner, Firebase project, and device.

#### Scenario: Open while offline
- **WHEN** the app opens without connectivity after a previous successful sync
- **THEN** it SHALL show the cached data with an offline or stale label rather than an empty history

#### Scenario: No cached data while offline
- **WHEN** the app opens without connectivity and the current partition has neither cached collector history nor imported ThinQ history
- **THEN** it SHALL show an explanatory empty state and retry action

#### Scenario: Archive-only history after restart with no sync metadata
- **WHEN** the owner reopens the app offline after restart with imported ThinQ history, no collector history, and null sync metadata
- **THEN** Home, Settings, and Energy SHALL recognize the archive as locally available history and distinguish it from remote collector sync
- **AND** the app SHALL NOT invent a successful-sync time, collector freshness, or remote query coverage, and SHALL retain the collector retry action

#### Scenario: Archive-only history remains available after remote failure
- **WHEN** a remote history refresh is offline or denied while the partition contains imported ThinQ history but no collector history
- **THEN** the app SHALL keep the archive visible, identify the remote sync/access outcome separately from local import availability, and offer retry or access recovery
- **AND** the app SHALL NOT fabricate successful-sync metadata or remote query coverage
