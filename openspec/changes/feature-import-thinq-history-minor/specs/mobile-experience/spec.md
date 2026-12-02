# Mobile Experience Spec Delta

## ADDED Requirements

### Requirement: Android owners can review a ThinQ history CSV
Android Settings SHALL offer ThinQ CSV import under History for the signed-in owner. The owner SHALL choose a file and confirm the archive preview before Airchive saves its readings.

#### Scenario: Preview a valid export
- **WHEN** the owner selects a valid ThinQ CSV
- **THEN** the app SHALL show the date range, counts of daily totals and readable hours, and counts of no-history days and unread hours on days with totals
- **AND** it SHALL report how many dates have a discrepancy beyond display rounding when any are found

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
- **THEN** Day SHALL show the labeled ThinQ daily total and available hourly values in kWh with the captured-hour count
- **AND** the app SHALL show explicit zero readings as zero, keep missing hourly values unavailable, and mark a difference beyond display rounding between the captured hours and the reported total

#### Scenario: Day with no ThinQ history
- **WHEN** the CSV reports no history for the selected date
- **THEN** Day SHALL label the ThinQ history unavailable for that date

#### Scenario: Week or month with overlapping sources
- **WHEN** a date has a usable finalized collector total and an imported ThinQ daily total
- **THEN** Week and Month SHALL use the finalized collector total for the date's reported daily measure and label any sampled subtotal independently

#### Scenario: Week or month with archive coverage
- **WHEN** a date has an imported ThinQ daily total and lacks a usable finalized collector total
- **THEN** Week and Month SHALL show the imported total as the labeled daily measure for that date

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
