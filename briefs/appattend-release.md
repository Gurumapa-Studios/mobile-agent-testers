# Appattend release check

Appattend is a brick-kiln attendance app. Test the following flows on the live
backend. Sign in with `test_account.md` if the app asks for login (level-2
manager). Only create data whose names start with `QA <persona>`; do not edit
or delete existing records. Stop after about 30-35 actions.

## 1. Worker and Naikey display
1. Go to Workers -> Add Worker. Add a worker `QA <persona> w1` with no phone
   number, save, and confirm it appears.
2. Open that worker's detail/profile. Report whether the assigned Naikey is
   shown by name (or "Direct" for none) instead of a raw `Naikey #<id>`, and
   whether a `STAMPED BY` attribution field is shown without layout breakage.
3. Open the New Naikey dialog, add `QA <persona> naikey` with no phone number.
   Confirm it saves and the Assigned Naikey dropdown shows its name without
   blank brackets `()`.

## 2. Stamp Types
1. Go to More -> `Stamp Types` and open it.
2. Report whether presets load without error and controls are usable.

## 3. Reports export
1. Go to the Reports screen (bottom navigation or More).
2. Pick a short date range that includes today, generate/preview the report,
   and look for a `Share CSV (Excel)` button.
3. Tap `Share CSV (Excel)` and report whether a share sheet or save action
   appears without an error/crash. If possible share to a notes/file app or
   just report the sheet contents.
4. Also report any layout overflow, cut-off text, or missing labels on these
   screens.

For each issue: screenshot number, steps, actual, expected, severity. If a
flow works, say so briefly in the summary.
