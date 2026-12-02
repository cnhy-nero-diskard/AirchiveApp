# Mobile Experience Spec Delta

## ADDED Requirements

### Requirement: Android owners can review a ThinQ history CSV
Android Settings SHALL offer ThinQ CSV import under History for the signed-in owner. The owner SHALL choose a file and confirm the archive preview before Airchive saves its readings.

#### Scenario: Preview a valid export
- **WHEN** the owner selects a valid ThinQ CSV
- **THEN** the app SHALL show the date range, counts of daily totals and readable hours, and counts of no-history days and unread hours on days with totals
- **AND** it SHALL show separate counts for dates with incomplete-coverage differences (reported total exceeds the readable-hour sum beyond rounding while hours are unread) and inconsistent readings (readable-hour sum exceeds the reported total beyond rounding, or a complete day differs in either direction)
- **AND** for either beyond-rounding difference it SHALL expose the reported total, readable-hour sum, and signed difference in accessible text

#### Scenario: Review an update to imported dates
- **WHEN** the owner reviews a CSV for import
- **THEN** the app SHALL explain that saving updates previously imported dates included in the file

#### Scenario: File cannot be read or validated
- **WHEN** the file is unreadable or fails validation
- **THEN** the app SHALL show why the import could not proceed and let the owner choose another file

#### Scenario: Owner cancels
- **WHEN** the owner cancels file selection or dismisses the import preview
- **THEN** the app SHALL keep the saved archive as it was before selection

### Requirement: Energy shows ThinQ archive readings with their source
When the current owner and AC have an archive, Energy SHALL offer a Jump to date action to select a historical date. It SHALL label the archive source and use the AC's Asia/Manila dates.

#### Scenario: Day with imported readings
- **WHEN** the owner selects a date with an imported daily total
- **THEN** Day SHALL show the labeled ThinQ daily total as the primary reported measure when no usable finalized LG total is locally available, and show available hourly values in kWh with the captured-hour count
- **AND** the app SHALL show explicit zero readings as zero and keep missing hourly values unavailable
- **AND** when a difference exceeds display rounding, an accessible notice SHALL include the reported total, readable-hour sum, and signed difference (reported total minus readable-hour sum); it SHALL label a higher reported total with unread hours as incomplete coverage and identify the unread-hour count without assigning the difference to those hours
- **AND** it SHALL label a readable-hour sum above the reported total, or a complete day differing in either direction, as inconsistent readings

#### Scenario: Day with no ThinQ history
- **WHEN** the CSV reports no history for the selected date
- **THEN** Day SHALL label the ThinQ history unavailable for that date

#### Scenario: Week or month with overlapping sources
- **WHEN** a date has a usable locally available finalized collector total and an imported ThinQ daily total
- **THEN** Week and Month SHALL use the finalized collector total for the date's reported daily measure and label any sampled subtotal independently

#### Scenario: Week or month with archive coverage
- **WHEN** a date has an imported ThinQ daily total and lacks a usable locally available finalized collector total
- **THEN** Week and Month SHALL show the imported total as the labeled daily measure for that date

### Requirement: Energy reported totals and sampled evidence stay separate
Energy SHALL choose one locally available measure per closed Manila date: usable finalized LG first, then ThinQ. A ThinQ `no_history` row SHALL NOT hide collector data. Day SHALL label its date's source/status. Week/Month SHALL sum one measure per reported date, show reported/missing-date counts and source composition, and never treat missing dates as zero. Sampled subtotal, query/measured coverage, and sample freshness SHALL remain separate and never be added to reported totals.

#### Scenario: Archive-only day reports explicit zero
- **WHEN** the selected date has an imported ThinQ daily total of zero and no locally available usable finalized LG total
- **THEN** the primary Energy summary SHALL show `0` kWh from ThinQ rather than an em dash, while the chart SHALL preserve explicit zero and unavailable-hour states

#### Scenario: No reported measure keeps the sampled label
- **WHEN** the selected period has usable collector samples but no locally available usable finalized LG or ThinQ daily total
- **THEN** the primary summary SHALL retain the sampled subtotal with an explicit sampled label and SHALL NOT present it as a reported total or measured zero

#### Scenario: Day has both collector and ThinQ readings
- **WHEN** the selected date has a usable locally available finalized LG total and collector intervals as well as an imported ThinQ total and hours
- **THEN** the primary reported measure SHALL use the LG total, and Day SHALL retain the collector chart and its quality evidence while showing the ThinQ total and hours separately
- **AND** neither source's hours SHALL be spliced into the other source's chart or subtotal

#### Scenario: No-history archive row does not hide collector data
- **WHEN** the selected date has a ThinQ `no_history` row and collector observations, including usable, missing, or invalid samples
- **THEN** Energy SHALL retain the collector chart and its quality evidence and label ThinQ history unavailable; a usable finalized LG total remains the reported primary measure, otherwise the sampled subtotal remains explicitly sampled rather than being hidden or relabeled as ThinQ

#### Scenario: Archive-only month reports imported totals
- **WHEN** a Month has imported totals for its closed dates and no locally available usable finalized LG totals
- **THEN** the primary summary SHALL show the sum of one ThinQ total per reported date with the ThinQ source and reported/missing-date counts
- **AND** explicit zero totals SHALL remain zero, and the sampled subtotal, coverage, and latest usable-sample freshness SHALL remain separate

#### Scenario: Mixed period counts overlap and missing dates
- **WHEN** a Week or Month contains a date with both a usable finalized LG total and a ThinQ total, archive-only dates, dates with no reported total, and sampled intervals
- **THEN** the primary summary SHALL sum one selected reported total per reported date, label the sum as covering only those dates, show reported and missing date counts and source composition, and SHALL NOT count missing dates as zero
- **AND** overlapping dates SHALL use the LG total once, source composition SHALL count the selected source per date, and sampled subtotal, query/measured coverage, and latest usable-sample freshness SHALL remain separate and SHALL NOT be added to the reported total

#### Scenario: Older imported date has no locally cached finalized total
- **WHEN** an imported date is older than the bounded finalized-total cache and no usable finalized total for that date is in local history
- **THEN** Week and Month SHALL label the ThinQ total as the fallback reported measure, and selecting the range SHALL NOT imply that the observation range loader fetched a finalized total

#### Scenario: Usable finalized total arrives after archive fallback
- **WHEN** a usable finalized LG total for an archived date later becomes locally available
- **THEN** Energy SHALL use that LG total for the date without adding it to the ThinQ total, while preserving the archive for separate display and future fallback

#### Scenario: Unusable finalized total does not override archive
- **WHEN** a locally stored LG daily total for an archived date is unfinalized, invalid, or has an unrecognized unit
- **THEN** Energy SHALL continue to use the ThinQ daily total for that date and SHALL keep the archive intact

## MODIFIED Requirements

### Requirement: Energy totals use only usable samples and keep coverage evidence
Sampled collector energy SHALL be presented as hourly or longer aggregates of five-minute samples, never as instantaneous power, and energy-per-time SHALL appear only as interval-average power from a recognized conversion.

#### Scenario: Energy eligibility preserves source and coverage distinctions
- **WHEN** the app aggregates energy samples or displays their coverage
- **THEN** Missing/non-finite, anomalous, failed-energy-read or unrecognized-unit values SHALL be excluded from usable sums while their status and evidence remain available. A separate live-state source failure SHALL NOT by itself discard otherwise usable energy. The app SHALL distinguish recorded query-cache coverage from usable measured coverage, SHALL label a sampled subtotal separately from finalized LG daily totals and local interval sums, and SHALL keep Asia/Manila day boundaries.

#### Scenario: Invalid sample in a selected day
- **WHEN** recorded query coverage includes an interval whose energy sample is invalid or has unknown units
- **THEN** that value SHALL be excluded from the usable sum, queried coverage SHALL NOT be presented as usable measured coverage, and the sample's status evidence SHALL remain available

#### Scenario: Finalized total differs from stored sums
- **WHEN** LG's finalized daily total differs from the local sum of usable samples
- **THEN** both measures SHALL be labeled distinctly with coverage context on the same Asia/Manila day

#### Scenario: Live-state source fails but energy remains usable
- **WHEN** an observation records a live-state source failure alongside valid recognized-unit energy without an energy failure or anomaly
- **THEN** usable energy SHALL remain in the sum while the independent state-source failure remains available as evidence

### Requirement: Energy day chart shows hourly consumption
When presenting collector readings, the Day view SHALL show 24 local-hour energy buckets in kWh, selectable values and quality status, and a separately labeled sampled daily subtotal. Week and month SHALL use daily aggregates. Missing, partial, anomalous and unknown-unit intervals SHALL remain distinguishable without inventing zeros; detailed coverage SHALL remain accessible.

#### Scenario: Incomplete hour
- **WHEN** an hour has usable and missing or invalid observations
- **THEN** its usable subtotal SHALL be marked partial and its quality evidence SHALL remain accessible

#### Scenario: No measured values
- **WHEN** an hour has no usable measurements
- **THEN** the chart SHALL show unavailable rather than measured zero
