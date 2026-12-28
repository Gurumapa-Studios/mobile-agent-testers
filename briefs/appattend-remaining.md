# Appattend: remaining checks (Naikey without phone, Stamp Types)

You are continuing a focused test of Appattend. Sign in with the test account
in `test_account.md` if needed (level-2 manager). The backend is live: only
create data with names starting with `QA <persona>`.

Do these two things first and keep the run short (stop after about 20 actions).

## Flow 3: add a Naikey without a phone number
1. Go to Workers -> Add Worker (or the New Naikey control).
2. Open the New Naikey dialog, enter `QA <persona> naikey`, leave the phone
   number empty, and save.
3. Report whether it saves. Then reopen the add-worker form and open the
   Assigned Naikey dropdown: report whether `QA <persona> naikey` appears
   without blank brackets like `()`.

## Flow 4: Stamp Types screen
1. Go to More, scroll to the `Stamp Types` tile (visible to this level-2
   manager) and open it.
2. Report whether presets load without an error and whether the screen is
   usable at this device's text size (controls/text cut off, overflow).

Report only issues in these flows; if both work, say so briefly and stop.
