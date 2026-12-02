# Proposal

## Why

The LG ThinQ energy chart export covers dates before Airchive began collecting five-minute observations. Importing it gives the owner a longer energy history and preserves the distinction between the reported daily total, readable hours, and gaps in the export.

## What Changes

- Add an Android Settings action to choose a ThinQ CSV, review its date range, coverage, and daily discrepancies, and confirm the import.
- Save imported days locally for the signed-in owner and configured AC. Re-importing a date updates that archived day.
- Let the owner jump to an archived date in Energy and inspect its daily total and hourly readings. Use the imported daily total in Week and Month when a usable finalized collector total is unavailable for that date.

## Capabilities

### New Capabilities

### Modified Capabilities

- `mobile-experience` covers the Settings import flow, date navigation, and source labels for imported readings.
- `telemetry-sync` covers CSV validation, local storage, and the lifecycle of archived history.

## Impact

The change adds an Android document picker to Settings, extends shared energy presentation, and adds a Room migration for owner-local archive records. It is a compatible new feature with an estimated minor release impact.
