# Appattend: login, account and More settings

Sign in with the test account in `test_account.md`. The backend is live: do
not delete or edit existing workers/Naikeys/managers. Never tap "Delete My
Account". Stop after about 40 actions.

## 1. Login and session
1. On the login screen check empty submit and a wrong password show clear
   errors (do not lock the account; use one wrong attempt only), then sign in
   with the correct account.
2. Check the server-address/connectivity option if visible; do not change the
   production server permanently. Report what the connect dialog looks like.
3. Force-close and reopen the app if possible (or background/foreground):
   report whether the session is still signed in.

## 2. More screen overview
1. Scroll the whole More screen. Report the cards/sections visible:
   profile card, Send & Save, Reports, Phone Settings, Factory & Help.
2. Check profile card shows name/email/phone/address. Open "My Info" (or
   "Change my info"): change only a display field on the test account (e.g.
   address to `QA <persona> test`), save, reopen and verify it persisted; restore
   the original value if you can.
3. Open the change-username (email) and change-password flows. Do NOT actually
   change the test account credentials; verify the fields, required
   current-password check, validation errors, and cancel cleanly.

## 3. Sync & storage
1. Report values shown for "Send to Office", "Saved in Phone", "Time Safe"
   (Protected?), and the Old Stamps shortcut.
2. Tap "Send to Office" with no pending data and report whether it handles the
   empty case cleanly (no endless spinner/error). Open Old Stamps shortcut.

## 4. Phone settings toggles
1. Toggle "Scan Sound", "Phone Shake", "Screen Stay On" off and on; report
   whether state persists after leaving and reopening More.
2. Open "Wait Time - Carrier" and "Wait Time - Driver": check current values,
   set a small value and save, reopen to confirm; restore original values.
3. If "Lock Phone" is present, open only its first dialog to inspect the PIN
   setup UI; cancel without setting a PIN (do not lock the shared emulator).

## 5. Help / Factory Info / logout
1. Open Factory Info and Help; report whether content loads and is readable,
   no overflow/clipping at this device's font size.
2. Tap Log Out, confirm, and verify the app returns to login. Sign back in
   (or report if you cannot).

Report layout/accessibility problems on these screens too.
