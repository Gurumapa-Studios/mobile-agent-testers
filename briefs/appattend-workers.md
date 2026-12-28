# Appattend: Workers, Naikeys, ledgers and QR

Sign in with the test account in `test_account.md`. Backend is live. Only
create records named `QA <persona> ...`; never edit/delete existing records
(only QA records you create this run). Stop after about 45 actions.

## 1. Workers list
1. Open Workers. Check the search box: search by a known worker name and by a
   numeric ID; report results and clear-search behavior.
2. Tap each role/filter chip (All/Carriers/Drivers): report whether filtering is
   correct and the chips are fully visible.
3. Check total worker count and whether the Add Worker button overlaps rows.

## 2. Add worker form
1. Add Worker: test required Name validation (empty save).
2. Check phone field: shows `+977`; optional; invalid short number and wrong
   prefix show clear messages; valid `9800000000` accepted. Report whether the
   error message clears after correction.
3. Check carrying capacity optional (leave empty and test a number), role
   Carrier/Driver selector, Assigned Naikey dropdown, and "New Naikey".
4. Create `QA <persona> w1` (no phone) and `QA <persona> w2` (phone
   `9800000000`). Verify both appear in the list and their data is correct.

## 3. New Naikey + assignment
1. Create Naikey `QA <persona> naikey` with no phone. Confirm it saves, dropdown
   shows it without `()`.
2. Check Naikey with phone also works if time allows. Do not edit existing
   Naikeys.
3. Assign `QA <persona> naikey` to one QA worker if editable.

## 4. Worker detail / profile / ledger
1. Open `QA <persona> w1`: check header (name, ID, role, phone, Naikey/
   contractor) is readable, no clipped fields. Check `STAMPED BY` card.
2. Open the QR Card action (tooltip "See QR Card"): verify QR/badge screen
   renders, test print/share/cancel. Do not print to a real printer.
3. Open "Verified Ledger": check attendance grid/calendar, day detail, empty
   state, navigation. Open Worker Profile: check all fields, edit
   address/name? only QA worker, save and confirm persistence.
4. Test "Stop Worker" on a QA worker (and re-activate if offered). Do not stop
   existing workers.
5. Open Attendance Report (from worker): check range/date selection, entries,
   Send button/dialog (cancel it).

## 5. Manage Workers (password-gated)
1. From More -> Workers open Manage Workers and check the password gate with a
   wrong password, then the test account password.
2. Inspect Add Many Workers dialog: fields, role selector, validation; add `QA
   <persona> bulk` via bulk add and verify.
3. Use "Change a Worker" on a QA worker: change type/capacity/Naikey and verify.
4. Use "Delete a Worker" to delete only a QA worker you created; verify list
   updates. Do not delete anything else.

Report every layout/overflow/accessibility issue with screenshots.
