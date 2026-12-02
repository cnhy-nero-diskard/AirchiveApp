# Design

## Context

Airchive's Android shell observes a Room history partition keyed by Firebase project, owner UID, and device ID. Energy uses Asia/Manila calendar periods and shows finalized collector totals separately from sampled interval sums. The ThinQ chart export supplies completed local dates, with an independently reported daily total repeated on each hourly row. The export has no device ID or time zone field.

## Goals / Non-Goals

The design covers the ThinQ chart CSV format, Android document selection, and on-device history for the configured AC. Each displayed value should keep its grain and source across file validation, storage, and Energy presentation.

## Decisions

### Validate a complete file before opening a write transaction

Use Android's document picker and read at most 2 MiB off the UI thread. The shared parser validates the header and the 24 unique hour slots in each closed date. Normalize energy to integer Wh and keep blanks nullable so explicit zero survives. Collapse the repeated daily value to one value per date after checking that the rows agree. Reconcile sums in integer Wh with a 5 Wh rounding allowance for each readable hour and for the daily total. Show the resulting counts and any discrepancy in the preview.

### Store the archive by owner, device, and date

Add one Room row per imported day within the existing history partition. It contains the reported daily Wh and 24 nullable hourly Wh values. This record matches the file's daily replacement unit and keeps the reported daily total independent of the readable hours. Include the archive in the local history snapshot. Run the commit under the coordinator's existing serialization for sync and account actions, rechecking the selected file's owner partition before the atomic upsert. Use partition clear for removal and explain in the confirmation that the CSV can restore the archive.

### Keep source and granularity visible in Energy

Use the existing Day, Week, and Month selection with a date picker for direct access to the archive. Day renders labeled ThinQ hours on a 24-hour axis with the source's precision and a separate daily total. Week and Month resolve a single reported daily measure per date, preferring a usable finalized collector total and falling back to the archived figure. Sampled subtotals and their original coverage keep their own labels. Date selection uses the existing bounded collector range loader.

## Risks / Trade-offs

- An unread hour can contain real energy → Show it as a gap and retain the independent daily total. A discrepancy can be documented without assigning the difference to an hour.
- The export lacks a device ID and time zone → Bind the import to the configured AC for the signed-in owner and use the AC's Asia/Manila time zone in validation and preview.
- Removing local history removes the archive copy → Explain how re-importing the original CSV restores those dates.

## Migration Plan

Add the archive table in the Room v2 to v3 migration and retain the existing v1 to v2 migration path. Verify that upgrades retain prior collector records and sync state. If the feature needs to be withdrawn after migration, use a forward build that can still open the upgraded database.
