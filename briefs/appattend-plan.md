# Appattend full test coverage plan

Appattend is a brick-kiln attendance app with offline-first SQLite storage,
local manager account, QR stamping, worker/Naikey ledgers, and exports.

Rules for every brief:
- Sign in with `test_account.md` if needed. Backend is LIVE — never delete or
  edit existing records; only create records whose names start with
  `QA <persona>`. Do not delete the account or use destructive settings.
- If a step is blocked by the test environment (no physical QR, no camera,
  permission dialog), record it as blocked, not as an app bug.
- Report every issue with screenshot number, steps, actual, expected, severity.
  Also state which flows passed.

## Briefs and what each one covers

| Brief | Feature area | Main checks |
|---|---|---|
| `briefs/appattend-auth-more.md` | Login/account/More settings | login validation, My Info edit, username/password change, sync card, toggles, wait times, Help/Factory Info, logout |
| `briefs/appattend-workers.md` | Workers, Naikeys, ledgers, QR | search/filter, add/edit/stop worker, phone optional + validation, capacity, Naikey assign/create, worker detail, profile, ledger, attendance report, QR card, Manage Workers (bulk add, change, delete a QA worker) |
| `briefs/appattend-stamp.md` | Stamp presets, camera, history | preset picker cards, edit mode add/edit/delete, attendance/material preset editor, camera controls (auto/manual, flip, torch, sound, keep awake), materials, Old Stamps filters, refresh/empty/error states, recent logs |
| `briefs/appattend-reports.md` | Report exports | all 4 report types, date scopes + custom range, role/Naikey filters, summary metrics, print/PDF preview, Share CSV, empty/no-data state, layout |

## Device / persona matrix

Run the four briefs on `malik` (Pixel 7, Android 14, dark) as the functional
baseline. Then repeat the heavy UI briefs with:

- `anna` — small phone, Android 11, 1.3× font (layout clipping)
- `grace` — Pixel 7, Android 14, 200% font + increased contrast (accessibility)
- `kenji` — Pixel 4, Android 11, flaky network (offline/sync behaviour)
- `lucia` — Pixel Tablet, Android 14 (tablet layout)

Arabic/RTL person not listed for Android in this repo; iOS personas cover
large text/dark themes separately if needed.

## Known environment limits
- Android emulator has no real camera QR to scan; QR stamping end-to-end needs
  a physical device or a camera/QR fixture. Camera controls and history can
  still be tested.
- Kiosk/Lock Phone and Delete My Account are destructive; test only with a
  disposable account, not the shared test account.
