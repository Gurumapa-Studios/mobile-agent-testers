# Appattend: manager hierarchy, permissions and scan visibility

This brief needs test accounts prepared before the run:
- `main` — main kiln manager (level 1)
- `l2a` — level-2 manager under `main`
- `l2b` — second level-2 manager under `main`

Credentials are in `test_account.md`. The live backend is shared: only use
records named `QA <persona> ...`; do not delete or edit existing records other
than QA records created for this run. Restore settings you change.

Because the Android emulator cannot scan a physical QR, pre-seeded stamps from
`l2a`, `l2b` and `main` are created before the run on a QA worker. Test the
visibility of those stamps from each account.

## 0. Prepare two level-2 accounts (if not already)
1. Sign in as `main`. Look through More and every menu for a way to create or
   manage level-2 managers. Report whether any screen exists (expected: none in
   the current app; API-only).
2. Sign out.

## 1. Main manager sees all level-2 scans
1. Sign in as `main`.
2. Open More -> Old Stamps: report whether scans from BOTH `l2a` and `l2b` (and
   `main`) appear, with names/material pills/trip numbers; filter by worker and
   date.
3. Open Home: check `Last Stamps` and summary counts include all level-2 scans.
4. Open a QA worker detail: check `STAMPED BY` shows the scanning manager(s);
   check Verified Ledger/Attendance report includes records.
5. Open More -> Report File: confirm all report types load and include all
   level-2 stamps (Daily / Production / Attendance / Workers List, CSV/PDF).
6. Check More shows `Report File`, `Workers & Materials`, `Stamp Types`, and
   Workers management tile.

## 2. Level-2 manager only sees own scans
1. Sign out and sign in as `l2a` (Old Stamps/Home clear local data on logout).
2. Open More -> Old Stamps: report whether ONLY `l2a`'s scans are visible,
   and whether `l2b`/`main` scans are absent. Use filters.
3. Open Home/Last Stamps and a QA worker detail/Verified Ledger: list what
   `l2a` sees. Report any `l2b`/`main` stamp, count or attribution leaking in.
4. Sign out, sign in as `l2b`, repeat: only `l2b` stamps visible, none from
   `l2a`/`main`. Pay special attention to stamps made on a worker whose open
   trip was started by another manager.
5. Sign back in as `main` as needed to verify same records are visible there.

## 3. Level-2 permissions (allowed vs not allowed)
As `l2a`, check each and report VISIBLE / HIDDEN / ERROR / WRONG REDIRECT:
1. Workers tab: Add Worker FAB (expected hidden); tapping it via any entry
   should not open the form.
2. Worker profile: Edit Profile and Stop Worker controls — are they visible,
   and what happens if used? (Backend should reject edits.)
3. More -> `Workers & Materials`: absent for L2.
4. More -> `Report File`: absent for L2; Reports/export not reachable.
5. More -> `Stamp Types`: visible; open it. Report if it works or redirects
   back to More. Also try editing a preset from the Stamp tab inline editor:
   add/edit/delete a `QA <persona>` preset — L2 is intended to be allowed.
6. More -> password-gated `Workers` (Manage Workers): visible? Does tapping
   open or redirect? If opened, verify password gate and that bulk add/
   change/delete are main-only.
7. More -> Factory settings `Workers & Materials` must not load for L2; direct
   navigation/tap should be blocked.
8. Worker list/roster should be visible to L2 for scanning (all workers in
   kiln), but create/edit/delete/Naikey create must be blocked.
9. More -> My Info/change username/password: L2 can edit OWN account only, not
   other managers.

## 4. Cross-manager edge cases to watch
1. Stamp on a worker who already has an open trip created by another manager:
   does the scanning L2 see their own stamp? Does the other manager see it?
   Does the main manager see both with correct `STAMPED BY`?
2. Main scans a worker whose open trip was started by L2: does L2 see main's
   stamp on that trip (leak)?
3. Attendance preset: L2 check-in/out on a worker already opened by another
   manager; report conflicts/leaks.
4. Restart app/re-login as same L2: does local data still show only own scans?
5. Try opening a restricted screen by tapping UI entries; report any bounce,
   blank screen, wrong error, or inaccessible-but-visible control.

Report every leak (any stamp visible to the wrong L2), missing own scan, wrong
permission, inconsistent UI, crash, and layout overflow with screenshot number,
steps, actual, expected, severity.
