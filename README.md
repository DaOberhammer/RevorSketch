# RevorSketch for skribbl.io

[![Version](https://img.shields.io/badge/version-4.5.0-blue)](manifest.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Free Chrome extension with a draggable cyberpunk panel for [skribbl.io](https://skribbl.io): draw from clipart/images and use a smart auto-guesser.

**By [revor](https://buymeacoffee.com/revor)** · [GitHub](https://github.com/DaOberhammer/RevorSketch)

---

## Features

| | |
|---|---|
| **Draw Tools** | Clipart search, image URL, file upload, drag & drop → automatic canvas strokes *(private lobbies)* |
| **Word Radar** | Smart auto-guesser with pace control, humanizer jitter, spam protection |
| **Panel** | Draggable UI, collapsible sections, live status strip |
| **Languages** | DE · EN · FR · ES · IT · PT · PL · NL · RU · TR |

---

## Installation

### Option A — Clone (recommended)

**Requirements:** [Google Chrome](https://www.google.com/chrome/) or Chromium-based browser (Edge, Brave, etc.)

```bash
git clone https://github.com/DaOberhammer/RevorSketch.git
cd RevorSketch
```

1. Open **`chrome://extensions`** in your browser
2. Enable **Developer mode** (toggle top-right)
3. Click **Load unpacked**
4. Select the project folder (`RevorSketch`)
5. Open **[skribbl.io](https://skribbl.io)** and press **F5** to refresh
6. The **REVORSKETCH** panel appears on the right side of the game

### Option B — Download ZIP

1. Go to [Releases](https://github.com/DaOberhammer/RevorSketch/releases) (or **Code → Download ZIP** on the repo)
2. Extract the ZIP to a folder, e.g. `C:\RevorSketch`
3. Follow steps 1–6 from Option A

### Option C — GitHub Desktop

1. Install [GitHub Desktop](https://desktop.github.com/)
2. **File → Clone repository** → `DaOberhammer/RevorSketch`
3. Follow steps 1–6 from Option A

---

## Installation (Deutsch)

1. Repository klonen oder ZIP herunterladen und entpacken
2. **`chrome://extensions`** öffnen
3. **Entwicklermodus** aktivieren (Schalter oben rechts)
4. **Entpackte Erweiterung laden** klicken
5. Den Projektordner auswählen (Ordner mit `manifest.json`)
6. **[skribbl.io](https://skribbl.io)** öffnen und mit **F5** neu laden
7. Das Panel **REVORSKETCH** erscheint rechts im Spiel

**Nach einem Update:** Erweiterung unter `chrome://extensions` neu laden, dann skribbl.io mit **F5** aktualisieren.

---

## First use

1. **Guessing:** Open the **Word Radar** section → enable **Auto Guesser** → adjust pace if needed
2. **Drawing (private lobby only):**
   - Check **Confirm private lobby**
   - Open **Draw Tools** → search clipart or paste an image URL → **Draw to canvas**
3. **Language:** Change UI language in the dropdown at the top of the panel

> Drawing assist and socket sniffer are disabled in public lobbies by design.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Panel does not appear | Reload extension + refresh skribbl.io (F5) |
| Word list missing | Same as above — reload extension, then F5 |
| Drawing does nothing | You must be the active drawer (toolbar visible) |
| Auto-guess too fast / spam kick | Lower pace slider; spam guard slows down automatically |
| Extension greyed out | Check `chrome://extensions` — re-enable if disabled |

---

## Development

**Run tests** (requires [Node.js](https://nodejs.org/)):

```bash
node tools/run-tests.js
```

**Project structure:**

```
RevorSketch/
├── manifest.json      # Extension config
├── content.js         # Main content script entry
├── page-bridge.js     # In-page bridge (MAIN world)
├── popup.html/js      # Toolbar popup
├── lib/               # Core modules (panel, guesser, drawer, i18n…)
├── data/              # Word lists (DE/EN)
├── icons/             # Extension icons
└── tools/             # Tests & dev scripts
```

---

## Disclaimer

Use responsibly. Auto-guess and drawing assist may be considered unfair in competitive or public games. RevorSketch includes safeguards for public lobbies, but **house rules always come first**.

**Not affiliated** with skribbl.io or its developers.

---

## More by revor

| Project | Game | Link |
|---------|------|------|
| **RevorSketch** | skribbl.io | you are here |
| **RevorGuessr** | GeoGuessr | [github.com/DaOberhammer/RevorGuessr](https://github.com/DaOberhammer/RevorGuessr) |
| **RevorWorldGuessr** | WorldGuessr | [github.com/DaOberhammer/RevorWorldGuessr](https://github.com/DaOberhammer/RevorWorldGuessr) |

---

## Support

RevorSketch is 100% free. If it helps you win a few extra rounds:

**[☕ Buy revor a coffee](https://buymeacoffee.com/revor)**

---

## License

[MIT License](LICENSE) — Copyright (c) 2026 revor