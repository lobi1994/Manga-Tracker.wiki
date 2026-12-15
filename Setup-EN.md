# Setup

## Steps

You need a Google account and about 15 minutes.

1. Create a new Google Sheet called “Manga Tracker”.
2. Under **Extensions → Apps Script**, paste the template script (`MangaTracker-Vorlage.gs` from the repository) and save.
3. Reload the sheet, choose **Manga Tracker → Einrichten** (set up) and grant the permissions.
4. In Apps Script, **deploy as a web app** (execute as: me, access: anyone).
5. Choose **Manga Tracker → App-Link anzeigen** (show app link), open the setup link in Safari on your device and add it to the home screen.

### Shortcut “Manga merken” (for Instagram ideas)

1. Create a shortcut, show it in the share sheet, input: URLs and text.
2. Add **Get contents of URL** with your app link, method **POST**, request body **Form**.
3. Fields: `fn` = `apiInboxNeu`, `key` = your key, `url` = shortcut input.
4. Show the response as a notification.

For text recognition, add the **Drive API** service in Apps Script, run `ocrBerechtigen` once and deploy a new version.

## Development

| Period (2026) | Step |
|---|---|
| 8 and 9 November | First version on GitHub (2.3) with template, security fix, English |
| 10 November | Overlay (2.5) and Instagram ideas (2.6 to 2.9) |
| 14 and 15 November | Faster start-up (2.10), Instagram reading directly in the app (2.11) |
| 16 November | Re-read (2.13) |
| 20 and 21 November | Tidier interface (2.14 and 2.15) |
| 2 to 15 December | Search in recommendations, Instagram filter (2.16), “site down” mark (2.17) |
