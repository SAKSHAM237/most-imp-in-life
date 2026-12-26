<div align="center">

# The Most Important Thing in Life (`most-imp-in-life`)

**Minimal, single-purpose React + Vite PWA media player with background playback persistence, Media Session controls, and Screen Wake Lock support.**

![React](https://img.shields.io/badge/React-19.3-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.3-646CFF?logo=vite&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-Enabled-FF6A00)
![Oxlint](https://img.shields.io/badge/Linter-Oxlint-000000)

[**Live Demo on Vercel**](https://most-imp-in-life.vercel.app) · [GitHub](https://github.com/SAKSHAM237)

</div>

---

## Overview

**The Most Important Thing in Life** is a focused, distraction-free web app built with **React 19** and **Vite 8**. It presents a single primary call-to-action button (`Listen to the most important thing in life` in audio mode, or `Watch the most important thing in life` in video mode) and handles mobile/desktop browser playback ergonomics cleanly in the background.

---

## Features

- **Unified Audio & Video Config (`src/mediaConfig.js`):** Switch seamlessly between a persistent `<audio>` player and a full-bleed `<video>` overlay with a close button by updating `MEDIA_SRC` and `MEDIA_TYPE`.
- **Background Playback & OS Controls (`MediaSession` API):** Registers `navigator.mediaSession` metadata and `play` / `pause` action handlers so playback stays controllable from OS lock screens and media notifications.
- **Screen Wake Lock Guard:** Acquires `navigator.wakeLock.request('screen')` while active and releases it automatically when paused, closed, or ended.
- **Accidental Close Protection:** Prompts via `beforeunload` if the user attempts to close the tab while playback is active.
- **Autoplay Policy Fallback:** Retries muted-then-unmuted playback if unmuted playback is blocked by browser autoplay restrictions.
- **PWA Support:** Ships with [`public/manifest.json`](public/manifest.json) (`standalone` display, `#ff6a00` theme color) and registers [`public/sw.js`](public/sw.js) in [`index.html`](index.html).
- **Custom Vite Asset Pipeline:** [`vite.config.js`](vite.config.js) explicitly includes `.mp3`, `.wav`, `.ogg`, `.m4a`, `.mp4`, `.webm`, and `.mov` files via `assetsInclude`.

---

## Project Structure

```text
most-imp-in-life/
├── public/
│   ├── favicon.svg
│   ├── icons.svg
│   ├── manifest.json       # Web app manifest (PWA standalone config)
│   └── sw.js               # Service worker registration & fetch fallback
├── src/
│   ├── media/              # Place target audio or video asset here
│   │   ├── README.md
│   │   └── download-[AudioTrimmer.com].mp3
│   ├── App.css
│   ├── App.jsx             # Player UI, WakeLock, MediaSession & beforeunload logic
│   ├── index.css
│   ├── main.jsx            # React 19 entry point
│   └── mediaConfig.js      # Exports MEDIA_SRC and MEDIA_TYPE ('audio' | 'video')
├── .oxlintrc.json          # Oxlint configuration
├── index.html              # Document shell & service worker registration
├── package.json
└── vite.config.js          # Vite + media assetsInclude configuration
```

---

## Swapping the Media File

1. Add your `.mp3`, `.wav`, `.ogg`, `.m4a`, `.mp4`, `.webm`, or `.mov` file into `src/media/`.
2. Update [`src/mediaConfig.js`](src/mediaConfig.js):

```js
import mediaFile from './media/your-file.mp3';

export const MEDIA_SRC = mediaFile;
export const MEDIA_TYPE = 'audio'; // 'audio' or 'video'
```

---

## Scripts

```bash
npm install
```

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server with HMR |
| `npm run build` | Build production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run `oxlint` checks across the codebase |
