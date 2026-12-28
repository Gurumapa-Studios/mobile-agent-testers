# Appattend: manager hierarchy, permissions and scan visibility

Accounts are in `test_account.md`:
- `main` — main kiln manager (level 1)
- `l2a` — level-2 manager under `main`

Backend is live. Do not edit/delete existing records or change credentials.
Restore any setting you change. Stop after about 40 actions.

Pre-seeded QA data (already created via the same batch-sync API the app uses):
- Worker `QA api w1` (worker_id 8): open trip started by `l2a`, then `main`
  added a second stamp. Stamps show `Manager 2l21` then `Main 2level Test Manager`.
- Worker `QA api w2` (worker_id 9): open trip started by `main`, then `l2a`
  added a second stamp. Stamps show `Main 2level Test Manager` then `Manager 2l21`.
These represent cross-manager scans on the same worker.

## 1. Main manager sees all level-2 scans
1. Sign in as `main`.
2. Open More -> Old Stamps: find `QA api w1` and `QA api w2`. Report whether
   BOTH stamps on both workers appear, with correct scanner names, and whether
   filters work.
3. Open Home: report whether `Last Stamps`/summary includes both QA workers /
   both managers' stamps.
4. Open worker detail for `QA api w1` and `QA api w2`: report `STAMPED BY`
   and Verified Ledger/attendance data shown.
5. Open More -> Report File: Daily/Production/Attendance/Workers List load and
   include QA records? Check CSV/Print briefly and cancel.
6. Report which More tiles are visible to main (Report File, Workers &
   Materials, Stamp Types, Workers management).

## 2. Level-2 manager only sees own scans
1. Log out and sign in as `l2a` (adminworker). Logout should clear local data.
2. Open More -> Old Stamps: report which QA workers/stamps are visible.
   Expected: only `l2a`'s own scans; `w2`'s `l2a` stamp should be visible to
   `l2a`; `main`'s stamps should NOT be visible. Record any missing own stamp
   or leaked main stamp.
3. Open Home/Last Stamps and each QA worker detail/ledger: report what `l2a`
   sees and whether any main stamp/count leaks in.
4. Log out and back in as `l2a` again if possible: report data still scoped.

## 3. Level-2 permissions (allowed vs not allowed)
As `l2a`, for each report VISIBLE / HIDDEN / ERROR / WRONG REDIRECT:
1. Workers tab: Add Worker FAB expected hidden; try any edit affordance.
2. Worker profile: Edit Profile and Stop Worker controls — visible? what
   happens when tapped/used on `QA api w1`? (Do not actually stop existing
   non-QA workers; if a save fails, report error.)
3. More -> `Workers & Materials`: expected absent for L2.
4. More -> `Report File`: expected absent for L2.
5. More -> `Stamp Types`: report whether it opens or redirects to More.
   Then open Stamp tab -> "Change types": add/edit/delete a preset named
   `QA <persona>` only; report whether L2 can edit presets from here.
6. More -> `Workers` password-gated Manage Workers tile: visible? Does tapping
   open the password screen or redirect? If it opens, check wrong password
   error and test account password (cancel before destructive actions).
7. More -> My Info / username/password: allowed for own account only; do not
   change credentials.
8. Report any control visible to L2 that server rejects, or server blocks that
   UI doesn't hide.

## 4. Cross-manager visibility edge cases (from seeded data)
1. As `l2a`: is the main manager's stamp on `QA api w1` visible in Old Stamps
   or Home? (This is a leak if yes.)
2. As `l2a`: is your own stamp on `QA api w2` visible? (This is missing if no.)
3. As `main`: are both stamps on both QA workers visible with correct names?

Report every leak, missing own scan, wrong permission, inconsistent UI, crash,
and layout overflow with screenshot number, steps, actual, expected, severity.
