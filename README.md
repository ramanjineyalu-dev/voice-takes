# Voice Takes

Record your script line by line in your own voice, get coaching, add feelings, and export a narration WAV with timed Telugu captions. Everything runs in the browser. Recordings stay on each phone.

## Deploy on Render (free static site)

1. Create a new GitHub repository, for example `voice-takes`.
2. Upload every file in this folder to the root of the repository (GitHub: Add file → Upload files → Commit).
3. In Render: **New → Static Site** → connect the repository.
   - Build command: leave empty
   - Publish directory: `.`
   - Click **Create Static Site**.
   Or use **New → Blueprint**, which reads `render.yaml` and also sets the cache headers.
4. Open the `https://<name>.onrender.com` link on a phone.

## Install on a phone

- **Android (Chrome):** tap **Install app** in the page header, or ⋮ → Add to Home screen / Install app.
- **iPhone (Safari):** Share → **Add to Home Screen** → Add.

Allow the microphone the first time you record.

## Updating

Push changes to GitHub and Render redeploys on its own. Installed apps pick up the new version the next time they're opened twice (once to download it, once to use it). When you change files, also bump `CACHE` in `sw.js` (for example `voicetakes-v5`).

## Two voices (for example, husband and wife)

- Tap **Assign voices** to mark which lines the second voice says (or write `{Wife}` before a sentence or quote in the script).
- Each person picks their own lines in the cue list's "Everyone's lines" menu and records only those.
- Different phones: tap **Send my takes**, share the file, and on the other phone tap **Add takes from a file**.
- On export, loudness is matched between the voices and each voice's style from Settings is applied, then the feelings.

## Notes

- Each phone keeps its own scripts and takes. Nothing is uploaded to Render.
- Smart feelings uses the Groq key entered on that phone and sends only the script text to Groq.
