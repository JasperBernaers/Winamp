# 🎵 Winamp Web Player

> **It really whips the llama's ass.**

A pixel-faithful recreation of the legendary **Winamp 2.x** skin in a single HTML file, connected directly to your **Spotify** account via the Spotify Web Playback SDK and PKCE OAuth — no backend, no server, no build step.

![Winamp Web Player](https://jasperbernaers.com/winamp/)

---

## ✨ Features

- **Authentic Winamp 2.x skin** — beveled chrome, phosphor green LED display, classic button layout
- **3 freely draggable windows** — Main Player, Equalizer, Playlist — drag anywhere on screen, double-click title bar to shade/unshade
- **32-bar spectrum analyser** — animated with peak hold, green→yellow→red colour gradient
- **11-band visual equalizer** — 8 built-in presets (Flat, Bass Boost, Treble, Loudness, Pop, Rock, Classical, Jazz)
- **Spotify connect** — play/pause, prev/next, stop, seek, volume, shuffle, repeat (off / context / track)
- **Playlist editor** — load your Recent, Top, or Liked tracks; click any track to play
- **PKCE OAuth** — your Client ID is stored locally in `localStorage`, never sent to any third party
- **No backend required** — single `index.html`, works on any static host (GitHub Pages, Netlify, etc.)
- **Keyboard shortcuts** — `Space` play/pause · `←/→` prev/next · `↑/↓` volume

---

## 🚀 Quick Start

### 1 — Serve the file

Open `index.html` directly in your browser, **or** serve it locally:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then open `http://localhost:8080`.

> ⚠️ **Must be served over HTTP/HTTPS** — the Spotify SDK will not work when opened as a local `file://` URL.

### 2 — Create a Spotify app

1. Go to [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and click **Create app**
2. Set the **Redirect URI** to your exact URL, e.g. `http://localhost:8080/` (trailing slash required)
3. Under **APIs used**, tick **Web Playback SDK**
4. Save and copy your **Client ID**

### 3 — Connect

1. Paste your Client ID into the setup panel on the page
2. Click **▶ Connect Spotify**
3. Log in and authorise — you'll be redirected back automatically

> **Spotify Premium required** for playback control. Free accounts can browse the playlist but cannot start/control tracks.

---

## 🌐 Deploy to GitHub Pages

1. Fork or clone this repo
2. Go to **Settings → Pages → Source → main branch / root**
3. Update your Spotify app's Redirect URI to `https://<your-username>.github.io/<repo-name>/`
4. Done — share the link

---

## 📁 File structure

```
winamp-web/
└── index.html   ← the entire player, self-contained
└── README.md
└── LICENSE
```

No dependencies, no `package.json`, no bundler.

---

## ⌨️ Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / Pause |
| `←` | Previous track |
| `→` | Next track |
| `↑` | Volume up |
| `↓` | Volume down |

---

## ⚠️ Disclaimer

This is an independent pilot POC concept and is **not affiliated with, endorsed by, or associated with Winamp, Llama3 LLC, Spotify, or any of their affiliates.**

All product names, logos, and brands are property of their respective owners. All company, product, and service names used in this project are for identification purposes only. Use of these names, logos, and brands does not imply endorsement.

---

## 📄 License

MIT — see [LICENSE](LICENSE)

Built by [jasperbernaers.com](https://jasperbernaers.com)
