# Appattend: Stamp presets, camera and history

Sign in with `test_account.md`. Live backend: only create presets/records
prefixed `QA <persona>`; restore any setting you change. Do not delete the
built-in/all presets or existing data. Stop after about 40 actions.

Note: the emulator has no physical QR/ID card to scan. Test the camera UI and
anything reachable without scanning; if a QR is needed for a step, record it
as blocked by environment, not an app bug.

## 1. Stamp tab / preset picker
1. Open the Stamp tab. List the stamp type cards shown and check each card's
   labels/values (e.g. Normal, Double, Hilo, Fried, attendance card if present).
2. Tap "Change types" (edit mode): test add a new stamp type `QA <persona>
   type`, edit its name/material/ask-when-stamping, save, then delete only your
   QA preset. Confirm "Keep at least 1 stamp type" when trying to delete the
   last one (use cancel).
3. Inspect the preset editor for: name required, material dropdown, attendance
   clock in/out option, "Ask when stamping", save/cancel validation.
4. If a materials list/edit is reachable here, test add `QA <persona> mat` and
   delete only it.

## 2. Camera screen
1. Open a stamp type to enter the camera screen. Handle camera permission
   prompt, report whether preview opens or shows a clear error if no camera.
2. Test Auto/Manual toggle (manual shows tap-to-scan button), flip
   front/back camera, torch/light button, sound toggle, keep-screen-on toggle.
   Report any missing/disabled controls.
3. Report camera-screen layout at this device size: overlays, recent stamps
   strip, "See all old stamps" link, top bar controls.
4. If a material prompt appears only after scanning and you cannot scan, note
   that the scan → material → stamp flow is blocked by no QR fixture.

## 3. Old Stamps / scan history
1. Open Old Stamps from More or the camera link. Check date filter, worker
   filter (All Workers dropdown), list rows, material pills, refresh button.
2. Filter to today/yesterday and pick a worker; report empty states and any
   error/retry UI.
3. Scroll pagination/load more if present. Check a row detail if tappable.

## 4. Offline/resilience note
If this run's network becomes unavailable, report what the Stamp tab and Old
Stamps show (cached data, offline banner, retry). Do not factory reset.
