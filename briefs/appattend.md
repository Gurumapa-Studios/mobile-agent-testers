# Appattend: worker/Naikey forms and stamp presets

Appattend is a brick-kiln attendance app. You are testing a specific set of
recent changes, not exploring the whole app. Sign in with the test account in
`test_account.md` if the app asks for login.

The backend is the live deployment. Only create data with names starting with
`QA <persona>` so it is easy to recognise and remove later. Do not delete or
edit existing workers, Naikeys, managers or presets.

## Flow 1: add a worker without a phone number
1. From the home screen open More -> Workers (or the Add Worker button).
2. Start adding a worker. Enter a name like `QA <persona> one`, leave the
   phone number empty, and save.
3. Report whether saving succeeds and whether the worker appears in the list.

## Flow 2: add a worker with a phone number
1. Add another worker `QA <persona> two` with phone `9800000000`.
2. Report whether the field shows the `+977` prefix, accepts 10 digits, and
   saves. Check what the worker detail/list shows afterwards.
3. Try an invalid phone (too short, or not starting with 97/98) and report
   whether the validation message is clear.

## Flow 3: add a Naikey without a phone number
1. In the add-worker flow (or Workers), open the New Naikey dialog.
2. Create a Naikey named `QA <persona> naikey` with no phone number.
3. Report whether it saves and whether the Naikey dropdown shows the name
   without blank brackets like `()`.

## Flow 4: stamp presets visible to managers
1. Open More and look for the `Stamp Types` tile.
2. Open it and report whether presets load without an error, and whether the
   screen is usable at this device's text size.
3. If you are signed in as a level-2 manager, also report whether `Stamp Types`
   is visible to you.

## What to report
Only report issues in these flows, plus any layout/accessibility problem you
hit on these screens (cut text, hidden buttons, unclear validation, crashes).
For each: screenshot number, steps, actual, expected, severity. If a flow
works, say so briefly in the summary.
