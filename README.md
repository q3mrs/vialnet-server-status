# VialNet 4 status page

The app reads `status.json` from this site:

- `{ "online": true }`  → Credits shows **Operational**, connecting works (and shows a Windows notification)
- `{ "online": false }` → Credits shows **Down**, connecting is refused with "Servers are currently down"
- site unreachable → Credits shows **Unknown**, connecting is still allowed

`index.html` just shows the current value as a big `true` / `false`.

## Deploy (once)

1. Make a free account at vercel.com.
2. In PowerShell, from this `status-site` folder:

   ```powershell
   npx vercel --prod
   ```

   Pick a project name such as `vialnet-status`. Vercel prints the URL, e.g.
   `https://vialnet-status.vercel.app`.
3. If the URL differs, put it in `StatusURL` in `../serverstatus.go` (keep `/status.json` at the end) and rebuild the app.

## Flip the switch

Edit `status.json` (`true` ↔ `false`) and run `npx vercel --prod` again. Takes ~10 s.

Easier from your phone: push this folder to a GitHub repo and import that repo in Vercel.
Then edit `status.json` on github.com and Vercel redeploys by itself.
