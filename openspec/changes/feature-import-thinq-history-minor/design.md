# Design

## Context

Airchive's Android shell observes a Room history partition keyed by Firebase project, owner UID, and device ID. Energy uses Asia/Manila calendar periods and shows finalized collector totals separately from sampled interval sums. The ThinQ chart export supplies completed local dates, with an independently reported daily total repeated on each hourly row. The export has no device ID or time zone field.

## Goals / Non-Goals

**Goals:** Keep ThinQ daily totals and hourly readings distinct from collector samples, and keep an import bound to the exact owner session and local-history state that launched it.

**Non-Goals:** Add a remote lookup for arbitrary historical finalized totals, infer missing dates as zero, or merge ThinQ hours into collector intervals.

## Decisions

### Validate a complete file before opening a write transaction

Use Android's document picker and read at most 2 MiB off the UI thread. The shared parser validates the header and the 24 unique hour slots in each closed date. Normalize energy to integer Wh and keep blanks nullable so explicit zero survives. Collapse the repeated daily value to one value per date after checking that the rows agree. Define the signed reconciliation difference as reported daily Wh minus the sum of readable hourly Wh, with an allowance of 5 Wh per readable hour plus 5 Wh for the daily value; equality with the allowance is within display rounding. If the reported total exceeds the readable sum beyond the allowance and any hour is unread, classify the date as incomplete coverage, not an inconsistency: unread hours may account for the difference, but do not allocate it. A readable sum exceeding the reported total beyond the allowance is inconsistent even when hours are unread; a complete day differing beyond the allowance in either direction is also inconsistent. Preserve and show the reported total, readable sum, and signed difference. Count incomplete-coverage dates separately from inconsistent dates in the preview and use distinct accessible Day notices.

### Store the archive by owner, device, and date

Add one Room row per imported day within the existing history partition. It contains the reported daily Wh and 24 nullable hourly Wh values. This record matches the file's daily replacement unit and keeps the reported daily total independent of the readable hours. Include the archive in the local history snapshot.

At document-picker launch, capture the exact owner session revision and that partition's history generation; carry the token through file selection, parsing, preview, and confirmation. Every identity-session transition invalidates the session revision, including same-UID reauthentication and A→B→A. A successful clear of the partition advances its history generation. Under the same serialization boundary as sync, account actions, and clear, recheck the exact partition and token immediately before the atomic archive upsert. Drop late picker/parse/preview results and never publish success for an invalidated token. The serialization order defines races: if clear/transition invalidation wins, the import writes nothing; if an import commit wins first, the subsequent clear removes it before clear completes. Use partition clear for removal and explain in the confirmation that the CSV can restore the archive.

### Keep source and granularity visible in Energy

Use the existing Day, Week, and Month selection with a date picker for direct access to the archive. For Day, the primary summary uses a usable, locally available finalized LG total when present, otherwise the archived ThinQ daily total; if neither exists, retain the existing sampled subtotal with an explicit sampled label. When both sources exist, preserve the collector chart and its quality evidence, and show ThinQ hours and total separately without splicing them into collector intervals. A ThinQ `no_history` row is not evidence that collector data is absent.

For Week and Month, select at most one reported daily measure for each closed Asia/Manila date: a usable finalized LG total already in the local history snapshot takes precedence over the archive, otherwise use the archived total. Sum selected measures once per date, show reported-date and missing-date counts plus collector/ThinQ source composition, and do not count absent dates as zero. If some dates lack a reported measure, label the shown sum as covering only the reported dates. Keep the sampled subtotal, queried/measured coverage, and latest usable-sample freshness independently labeled; imports do not create collector samples, coverage, or freshness.

Precedence is deliberately limited to finalized totals already available locally. The bounded initial sync exposes only the latest 30 finalized totals, and the selected-range loader fetches five-minute observations only. An older imported date therefore remains the labeled fallback until a usable finalized LG total is later cached through existing authorized sync; that update changes the displayed daily measure but never removes or adds to the archive. A bounded historical-total lookup would require a separate access-contract decision and is not part of this design.

## Risks / Trade-offs

- An unread hour can contain real energy → Show it as a gap and retain the independent daily total. A discrepancy can be documented without assigning the difference to an hour.
- The export lacks a device ID and time zone → Bind the import to the configured AC for the signed-in owner and use the AC's Asia/Manila time zone in validation and preview.
- A bounded local finalized-total cache may not contain an older collector total → Label archive fallback as locally available precedence, keep its provenance visible, and update the measure if a usable collector total later arrives.
- A clear or session transition can race a pending import → Use session/history generations and one serialized commit boundary; the winning order either rejects the pending import or clears its committed result.
- Removing local history removes the archive copy → Explain how re-importing the original CSV restores those dates.

## Migration Plan

Add the archive table in the Room v2 to v3 migration and retain the existing v1 to v2 migration path. Verify that upgrades retain prior collector records and sync state. If the feature needs to be withdrawn after migration, use a forward build that can still open the upgraded database.
