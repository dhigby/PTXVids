# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

PTXVids is a standalone, self-contained web application for hosting Paratext 9 video training content. It ships 140 MP4 training videos with bilingual (English/French) subtitles in a single-page HTML application — no build step, no framework, no npm dependencies.

## Running the App

Because subtitles are injected as Data URIs and video paths use relative references, the app requires an HTTP server — it will not function correctly when opened directly as a `file://` URL.

```bash
# Python (quickest)
python -m http.server 8080

# Node.js
npx serve .
```

Then open `http://localhost:8080/Paratext%209%20Video%20Training.html`.

## Architecture

All application code lives in two files:

- [Paratext 9 Video Training.html](Paratext%209%20Video%20Training.html) — the entire SPA: HTML structure, embedded CSS, and ~400 lines of vanilla JavaScript
- [subtitles.js](subtitles.js) — a single `const subtitleData = { ... }` object (~1 MB) with 205 WebVTT subtitle tracks keyed by video base name

### Data Flow

1. **Video metadata** is stored as HTML tables inside hidden `<div class="data-category">` elements at the bottom of the HTML file (lines ~266–1348). JavaScript parses these on `DOMContentLoaded` into an `allVideos` array.
2. **Playback**: clicking a video card sets `videoPlayer.src` to the filename (relative path, same directory as the HTML).
3. **Subtitles**: on video load, the app looks up `subtitleData["BaseName"]` and `subtitleData["BaseName.fr"]`, encodes them as `data:text/vtt` URIs, and injects `<track>` elements into the video player.
4. **Progress tracking**: a `timeupdate` listener marks videos watched (≥90% complete) in `localStorage` under the key `watchedVideos`.

### Key JavaScript Functions (all in the HTML file)

| Function / block | Purpose |
|---|---|
| `dataCategories.forEach(...)` | Parses hidden tables → builds `allVideos` |
| `renderPlaylist(filterText)` | Populates the sidebar video list |
| `updateStats()` | Updates the "Watched: X / Y" counter |
| `videoPlayer` timeupdate listener | Detects 90% completion, updates localStorage |
| `resetBtn` click handler | Clears watched history from localStorage |

### Categories

Videos are grouped in the embedded HTML tables as: `Training`, `Administration`, `Advanced Training`. An `All Videos` pseudo-tab is generated dynamically.

## Editing Video Metadata

To add, remove, or rename a video, edit the `<div class="data-category">` tables inside the HTML file. Each row follows:
```html
<tr>
  <td>SeqNo</td>
  <td><a href="filename.mp4">Display Title</a></td>
  <td>Duration</td>
  <td>Description</td>
</tr>
```

## Editing Subtitles

`subtitles.js` keys use the pattern `"Title ¦ Version ¦ SeqNo.lang"` (e.g., `"Arranging windows ¦ 9 ¦ 0.2.1d.en-CA"`). The matching logic in the HTML strips the file path and extension from the MP4 filename to produce a base name for lookup. French variants append `.fr` to the same base name.
