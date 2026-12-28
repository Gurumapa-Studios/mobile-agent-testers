# Appattend: Reports and exports

Sign in with `test_account.md`. Live backend. Read-only checks: do not edit
existing data. You may inspect every report; export/share but cancel any
external send. Stop after about 35 actions.

## 1. Reports screen
1. Open More -> "Report File" (or Reports). List the report type tabs
   (Daily Report, Production Report, Attendance Report, Workers List) and
   report whether tabs scroll/reach all four.
2. Check the date chips (Today, Yesterday, Last 7 Days, Custom) and Custom
   range picker: pick a valid range and cancel/invalid range handling.
3. Check role filter (All Workers / Carriers only / Drivers only) and Naikey
   filter (All Naikeys / No Naikey / a specific Naikey) if shown.

## 2. Each report type
For each of Daily Report, Production Report, Attendance Report, Workers List:
1. Select Today (or a date with data), wait for load, and report summary
   counts/cards, list sections, totals, and the date/worker labels.
2. Note any missing data, wrong date range, broken totals (e.g. totals not
   summing rows), wrong Naikey/stamped-by labels, or empty-state text that
   looks wrong. It is fine if some days have no records.
3. On at least one report with rows, open a row/detail or scroll to check long
   lists and pagination if present.

## 3. Print / PDF
1. Tap "Print / Preview" and report whether Android print preview opens with
   a valid page count and readable content; cancel/back out.
2. If a PDF share/download button exists, test it and cancel the share sheet.

## 4. Share CSV
1. Tap "Share CSV (Excel)" for each report type that shows it (at least Daily
   Report and Workers List). Report the filename and that the Android share
   sheet opens without error; cancel.
2. If you can share to a file/notes app and reopen, verify headers include
   Naikey and Stamped By columns where expected. Do not send externally.

## 5. Empty/error states
1. Pick Yesterday or Custom on a range likely to have no data and report the
   empty state. If possible enable airplane mode briefly to test error/retry
   handling, then restore network.

Report layout/truncation/accessibility findings on these screens.
