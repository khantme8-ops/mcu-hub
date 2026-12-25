# MCU Hub

A static, mobile-friendly MCU movie catalog for GitHub Pages.

## Files
- `index.html` — responsive catalog UI, search, phase/saga filters and detail modal.
- `movies.json` — movie metadata loaded by the frontend.
- `assets/fallback-poster.svg` — local poster fallback.

## Run locally
Open `index.html` through a local static server, or enable GitHub Pages.

## Enable GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then Save.
4. Wait for the Pages deployment. The public URL will appear in Settings → Pages.

## Add catalog entries
Edit `movies.json` and follow this schema:
`id,title,year,phase,saga,quality,duration,poster,synopsis,msg_id`

Use poster images that you own, have licensed, or are otherwise authorized to publish. The fallback SVG is used whenever a poster fails to load.

## Telegram integration (later)
In `index.html`, replace `YOUR_BOT_USERNAME` with the username of your Telegram bot. The buttons remain inactive until a movie has a valid `msg_id` and a bot username is configured. Connect delivery only to media or files you own or are authorized to distribute. This frontend does not host or contain movie files.

## Notes
MCU Hub is an independent fan-made catalog and is not affiliated with Marvel Studios or The Walt Disney Company.
