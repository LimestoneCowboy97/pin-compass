# Pin & Compass (web app)

Save where you parked with one tap, then walk back using a compass arrow and the straight-line distance. Works offline once it has loaded, with no account.

## Files
- `index.html`: the whole app
- `sw.js`: caches the app so it opens with no signal
- `manifest.webmanifest`, `icon*.png`, `icon.svg`: let you add it to your home screen

## Put it online (needs HTTPS, because phones only share GPS and compass with secure sites)
Pick one:
1. **Netlify Drop (easiest, from a computer):** go to https://app.netlify.com/drop and drag this whole folder onto the page. You get an https link right away.
2. **GitHub Pages:** create a repository, upload these files, then go to Settings > Pages > Deploy from branch `main`, folder `/`.
3. **Cloudflare Pages or Vercel:** upload the folder as a static site.

## Install on your phone
- **iPhone (Safari):** open the link, tap Share > Add to Home Screen. The first time you use the compass, tap "Tap to start compass" and allow Motion & Orientation.
- **Android (Chrome):** open the link, tap the menu > Install app (or Add to Home screen).

## Test it
1. Open it outdoors, tap **Park here**, and allow location.
2. Walk 100 m away, reopen the app, and follow the arrow.
3. Turn on airplane mode and reopen the app. It should still load and point the way. GPS keeps working without a signal.

## Notes
- Free version: one pin, compass, distance, m/ft switch, Open in Maps, clear with undo.
- Pro features from the PRD (several pins, sharing, history, widgets, watch apps) need the native apps.
- Compass accuracy depends on the phone. Keep it away from car bodies and magnetic cases. When the arrow is unsure, the app falls back to your walking direction and says so.
