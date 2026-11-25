# Architecture

```
Web app (GitHub Pages) -------+
Safari overlay (optional) ----+--> Google Apps Script --> Google Sheet
Shortcut "Manga merken" ------+          |
                                         +-- AniList, MangaUpdates, WEBTOON feed
                                         +-- Drive (covers, text recognition, backups)
                                         +-- Email to yourself
```

## The parts

1. **Web app** (`index.html`): the interface, the same for all users. A Python script builds it from the source files.
2. **Apps Script**: the backend in your own sheet. It checks the key on every call, reads and writes the data and runs the scheduled tasks.
3. **Google Sheet**: the database.
4. **Overlay**: optional add-on script for Safari.
5. **Shortcut**: sends shared Instagram posts to the script.

## Flow of an Instagram idea

1. Share a post; the shortcut sends link and key to the script.
2. The link lands in the “Inbox” sheet.
3. The script reads caption and image text and looks for matching titles.
4. The app shows the matches for you to choose.
