# Odyssey

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg) ![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-yellow.svg)

Generate and interact with AI video streams in real time, right from your browser. This is a single-page web application for the [Odyssey](https://odyssey.ml) real-time AI video generation API — connect with your API key, generate video from text or image prompts, interact with live streams, manage recordings, and run scripted simulations.

## Features

- **Real-time WebRTC streaming** -- Start a video stream from a text prompt (with optional image input) and interact with it live
- **Split-panel layout** -- Controls on the left, live video viewport on the right with YouTube-style controls (fullscreen, PiP, screenshot, mute)
- **Recordings browser** -- List, view, and download stream recordings as MP4
- **Simulation runner** -- Build multi-step scripts with a visual editor, run them as async jobs, and poll for results
- **Dark mode** -- Automatic system detection with manual toggle, persisted in localStorage
- **Command palette** -- Press `Cmd+K` to quickly access any action
- **Prompt history** -- Arrow keys cycle through previously sent prompts
- **Drag-and-drop script builder** -- Reorder simulation entries by dragging
- **Resizable sidebar** -- Drag the divider to adjust panel widths
- **Auto-reconnection** -- Recovers dropped connections up to 3 times with exponential backoff
- **Click-to-copy** -- Copy stream IDs, job IDs, and session IDs with one click

## Demo

> Screenshots and demo videos coming soon. To see it in action, follow the [Getting Started](#getting-started) instructions below.

## Getting Started

### Prerequisites

- An Odyssey API key (starts with `ody_`). Get one at [odyssey.ml](https://odyssey.ml).
- A modern browser (Chrome, Firefox, Safari, Edge).

### Setup

No build step, no dependencies, no bundler. Open the file directly:

```bash
open sample-app.html
```

Or serve it locally:

```bash
npx serve .
```

Then paste your API key and click **Connect**.

### How to Use

1. **Connect** -- Enter your API key and click Connect. The key is saved in localStorage for convenience.
2. **Start a stream** -- Type a prompt (e.g. "A cat sitting on a windowsill") and press Enter or click the play button.
3. **Interact** -- While streaming, type a new prompt to steer the video in real time.
4. **End** -- Click the stop button to end the stream. The recording becomes available shortly after.
5. **Recordings** -- Switch to the Recordings tab to browse, view, and download past streams.
6. **Simulations** -- Switch to the Simulations tab to build scripted action sequences and run them as background jobs.

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Enter` | Connect (in API key field) / Send or Interact (in prompt field) |
| `Shift+Enter` | New line in prompt |
| `Arrow Up/Down` | Cycle through prompt history (when prompt is empty) |
| `Cmd+K` / `Ctrl+K` | Open command palette |
| `Escape` | Close command palette |

## Architecture

The entire application is a **single HTML file** (`sample-app.html`) containing all markup, styles, and JavaScript. There is no build process, no framework, and no `node_modules`.

The Odyssey SDK is imported at runtime from `esm.sh`:

```js
import { Odyssey } from 'https://esm.sh/@odysseyml/odyssey';
```

```
.
├── sample-app.html    # Complete single-file application (HTML + CSS + JS)
├── .gitignore
└── README.md
```

## Requirements

- [Odyssey API access](https://odyssey.ml) with a valid API key
- Any modern web browser with WebRTC support

## Deployment

Since this is a single HTML file with no build step, you can deploy it anywhere that serves static files — including **GitHub Pages**. Simply push `sample-app.html` to your repo, enable GitHub Pages in your repository settings, and it's live.

## License

MIT
