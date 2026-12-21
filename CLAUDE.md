# Richmond Rd house app

Vanilla JS single page (`public/index.html`), Netlify Functions (`netlify/functions/`), Netlify Blobs. No build step. Push to `main` and Netlify deploys.

## Swapping a housemate (Bernard says "X sai, Y entra")

1. `lib/core.mjs`:
   - In `USERS`, replace the leaving person's entry with `{ id: '<new id, lowercase a-z>', name: '<display name>' }`. Keep the position in the list.
   - Append to `FORMER`: `{ id: '<leaving id>', name: '<leaving name>', replacedBy: '<new id>' }`. Never remove old `FORMER` entries (old records use them for names).
   - On first request after deploy, `migrateHousemates()` moves the leaver's roster slots and swap overrides to the new person, removes the leaver from payments and pending swaps, and deletes their login. History stays.
2. `public/index.html`: in the payment form default (`e.users || [...]`), replace the leaver's id with the new id.
3. Check: `node --check` on the changed files, then test the migration against a stubbed `@netlify/blobs` (seed rosters/payments/auth with the old id, call the API, confirm members/overrides/payments).
4. Commit and push to `main`.
5. Give Bernard his steps (in Portuguese):
   - Me → House setup → Reset someone's PIN: set the new person's PIN (a yellow box shows who has no PIN).
   - Payments → Set up a payment for the new person's rent (amount and frequency as Bernard says; fortnightly $550 or weekly $275 to Bernard so far). Check the old rent no longer lists the leaver.
6. Write the welcome email from `docs/welcome-message.md`, filling in name, PIN (only if Bernard gives it) and rent.
