# 🎵 GROOVEBOX — Music Player

A stylish, fully-featured browser-based music player built with vanilla HTML, CSS, and JavaScript.

---

## 📁 Project Structure

```
music-player/
├── index.html          ← Main HTML structure
├── css/
│   └── style.css       ← All styles (dark retro-futuristic theme)
├── js/
│   └── app.js          ← All JavaScript logic
└── README.md
```

---

## 🚀 How to Run

1. **Double-click `index.html`** — opens directly in any modern browser.
2. No server, no build step, no dependencies to install.
3. An internet connection is needed to load Google Fonts and stream demo tracks.

---

## ✨ Features

| Feature | Details |
|---|---|
| ▶ Play / Pause | Click the main button or press `Space` |
| ⏮ Previous | Goes to start of track if >3s in, else previous |
| ⏭ Next | Advances to next track in order or shuffle |
| 🔀 Shuffle | Randomizes play order without repeats |
| 🔁 Repeat | Loops the current track |
| 🔊 Volume | Drag slider or use ↑ ↓ arrow keys |
| 🔇 Mute | Click the speaker icon or press `M` |
| 📋 Playlist | Click any track to jump to it |
| ⏩ Autoplay | Automatically plays next track on finish |
| ⏱ Progress Bar | Click or drag to seek anywhere in the track |
| 🎨 Visualizer | Animated bars appear while playing |
| 💿 Spinning Disc | Album art disc rotates while playing |

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|---|---|
| `Space` | Play / Pause |
| `→` | Seek forward 5 seconds |
| `←` | Seek back 5 seconds |
| `↑` | Volume up |
| `↓` | Volume down |
| `N` | Next track |
| `P` | Previous track |
| `M` | Toggle mute |

---

## 🎵 Adding Your Own Music

In `js/app.js`, find the `playlist` array and add entries like:

```javascript
{
  title:   "Song Name",
  artist:  "Artist Name",
  album:   "Album Name",
  src:     "path/to/your/song.mp3",   // local file or URL
  color:   "#ff6b35",                  // accent color (hex)
  initial: "S"                         // letter shown on disc
}
```

---

## 🛠 Technologies Used

- **HTML5** — semantic structure, `<audio>` element
- **CSS3** — custom properties, keyframe animations, grid/flexbox
- **Vanilla JavaScript** — zero frameworks, zero dependencies
- **Google Fonts** — Syne (display) + DM Mono (monospace)

---

## 📝 Notes

- Demo tracks are streamed from the Internet Archive (public domain classical music).
- For local `.mp3` files, some browsers block `file://` cross-origin; use a local server like VS Code Live Server or `python -m http.server`.
