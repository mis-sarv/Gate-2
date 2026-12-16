# Gate-2 link — deploy guide

`https://<site>/gate-2/` opens the **Gate-2 app directly** (login page, then the gate). The launcher / Apps page is never shown.
Only users who have the **Gate-2 app right** can log in on this link; every guard uses his **own Emp Code + PIN**, so entries, PIN checks and approvals carry his name.

## Files in this folder (upload the whole folder)

| File | What it is |
|---|---|
| `index.html` | Login page of this link (goes straight into the gate when a guard is already logged in here) |
| `gate_2.html` | The Gate-2 app (a copy of the normal page) |
| `tw/`, `ios-*.css/js`, `offline-sync.js`, `sync-button.js`, `upload-guard.js`, `live-assist.js`, `caps-input.js`, `hover-tip.js`, `sso-preboot.js`, `sarv-qr.js`, `tw-guard.js`, `gate-link.js`, `gate-reports.js` | The shared files the gate page needs, **copied into this folder** |
| `gate-entry-core.js` | Link layer: login helpers, offline guard login, "this session belongs to this gate's link" |
| `sso-gate-link.js` | `sso-gate.js` whose "go to login" goes to `index.html` |
| `sql/GATE_LINK_MIGRATION.sql` | Server part (one file for both gates, same as `../sql/GATE_LINK_MIGRATION.sql`) |

**The folder is self-contained** (no `../`): it can be deployed on its own, in its own Git repo or on its own host / domain. Nothing else of the ERP site is needed except the Supabase server (the same one, URL and key are inside `gate-entry-core.js` and the gate page).

## Deploy

1. **SQL (Supabase SQL Editor):** run `sql/GATE_LINK_MIGRATION.sql` (idempotent; it serves both links). Run it **again** when this file changes: the version of 2026-12-16 (evening) adds the Employee dropdown list and the wrong-PIN wait.
2. **Upload / push the whole folder** to the site root (or to its own repo / host). The link is then `https://<site>/gate-2/` (if the folder is the root of its own repo / site, the link is just `https://<site>/`).
3. **Rights:** Admin Panel › Users › Apps: switch **Gate-2** ON for each guard of this gate. Without it the login says "You do not have access to Gate-2". The Admin has every right.
4. Give the guards the link (bookmark it, or Chrome ⋮ › Add to Home screen while on the page).

## How it works

- Login (`gate_link_login`) checks the Emp Code + PIN and the gate's app right **on the server**, then creates the guard's own ERP session limited to this gate's app (nothing else opens with it). **Wrong PIN:** the 1st and 2nd wrong try cost no wait; from the 3rd the Emp Code waits **1 minute, then 2, 3 … minutes** (up to 60), shown as a countdown instead of the PIN box (the server counts, so every phone shows the same time; a right login clears it).
- **Employee Code dropdown:** the login page opens a popup list of the users who have this gate's app right (name + code, with a search box); tap one, then enter the PIN. The last list is kept on the phone for offline use; without a list the code can be typed.
- The session is kept in the browser (30 days, like every ERP session). The gate's **Log out** = the next guard logs in on the same link (his gate entries stay on the phone).
- A session made on the other gate's link is refused here: the login page shows again.
- **Offline:** a guard who logged in on this phone before can log in again without internet for 7 days (his PIN is kept as a salted SHA-256, `OFFLINE_LOGIN` in `gate-entry-core.js`).

## Notes

- On the same domain as the launcher, opening this link replaces a launcher login of that browser (use gate phones for the gate links). On its own domain there is no such mix.
- Clearing Chrome's site data removes the login and any gate entries not yet sent to the server.
- Shared files are copies: after a change in the main project regenerate and push again: `node make-tw.js` (if needed) → `node make-gate1.js` → `node make-gate-links.js`.
