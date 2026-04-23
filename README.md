# Paratext 9 Video Training Library

A self-contained, browser-based video player for Paratext 9 training content. Hosts 140 training videos with bilingual (English and French) subtitles — no server, no build step, no external dependencies.

## Contents

| Type | Count |
|---|---|
| Training videos (MP4) | 140 |
| Subtitle files (SRT) | 205 |
| Application files | 2 |

## Running

The app requires an HTTP server because subtitles are injected as Data URIs (a `file://` URL will block them due to browser security restrictions).

```bash
# Python
python -m http.server 8080

# Node.js
npx serve .
```

Then open `http://localhost:8080/Paratext%209%20Video%20Training.html`.

## Features

- **Category tabs** — Training, Administration, Advanced Training, All Videos
- **Real-time search** — filter by title, description, or sequence number
- **Bilingual subtitles** — English and French tracks per video (where available)
- **Watch progress** — videos marked complete at 90% watched; progress stored in browser localStorage
- **Sticky video player** — player stays visible while scrolling the playlist

## File Structure

All files live in a single flat directory:

```
Paratext 9 Video Training.html   ← entire application (HTML + CSS + JS)
subtitles.js                      ← all subtitle data (~1 MB WebVTT, loaded by the HTML)
*.mp4                             ← training videos (must be in same directory as HTML)
*.srt                             ← source subtitle files (used to generate subtitles.js)
```

## Adding or Updating Videos

1. Place the new `.mp4` in the same directory as the HTML file.
2. Add a row to the appropriate `<div class="data-category">` table inside `Paratext 9 Video Training.html`:
   ```html
   <tr>
     <td>SeqNo</td>
     <td><a href="filename.mp4">Display Title</a></td>
     <td>Duration</td>
     <td>Description</td>
   </tr>
   ```
3. To add subtitles, add entries to `subtitles.js` keyed by the video base name (see existing entries for the naming convention).
