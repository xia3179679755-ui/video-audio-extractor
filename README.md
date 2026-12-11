# Audio Extractor

[![Frontend](https://img.shields.io/badge/frontend-pure%20static-HTML5?logo=html5&logoColor=white)](https://github.com/xia3179679755-ui/video-audio-extractor)
[![Processing](https://img.shields.io/badge/processing-local%20in%20browser%20%C2%B7%20zero%20upload-success)](https://github.com/xia3179679755-ui/video-audio-extractor)
[![Live Demo](https://img.shields.io/badge/use%20online-GitHub%20Pages-181717?logo=github&logoColor=white)](https://xia3179679755-ui.github.io/video-audio-extractor/)

**English** · [简体中文](README.zh-CN.md)

A static web tool that extracts audio from video **entirely in your browser**. Your video never reaches a server — transcoding runs inside [ffmpeg.wasm](https://github.com/ffmpegwasm/ffmpeg.wasm), conversion needs no network, and you can export MP3 / WAV / AAC.

**[👉 Use it online](https://xia3179679755-ui.github.io/video-audio-extractor/)**

## Features

- 🎬 **Wide input support**: MP4, MOV, MKV, AVI, WebM, FLV, M4V and other common formats
- 🎧 **Three export formats**: MP3 (best compatibility), WAV (lossless PCM), AAC (smallest)
- 🎚️ **Selectable quality**: MP3/AAC at 128 / 192 / 320 kbps; WAV fixed at 16-bit PCM
- 🖱️ **Drag and drop**: drop or pick a video, watch a live progress bar, cancel mid-conversion
- ▶️ **Preview**: audition the result in the page and download it directly
- 🔒 **Privacy first**: all processing happens locally, nothing is uploaded; the FFmpeg runtime ships inside the repository and works offline

## Requirements

- A modern browser with WebAssembly support (Chrome, Edge, Firefox, Safari all work)
- The page must be served over **HTTP(S)** (a local server or GitHub Pages) — **double-clicking `index.html` will not work**, because the `file://` protocol cannot load wasm modules

## Usage

### Option 1: online (recommended)

Open the GitHub Pages deployment:

**https://xia3179679755-ui.github.io/video-audio-extractor/**

**Flow**: ① drop or choose a video → ② pick format and quality → ③ click "Extract audio" → ④ preview and download.

### Option 2: Windows one-click launcher

Download [`OpenAudioExtractor.bat`](https://github.com/xia3179679755-ui/video-audio-extractor/releases/download/v1.0.1/OpenAudioExtractor.bat) (Release v1.0.1) and double-click it to open the online page in your default browser.

> That file is only a shortcut to the GitHub Pages address, so it needs a network connection.

### Option 3: run locally

Any static file server works, for example:

```bash
# Python
python -m http.server 8000

# or Node.js
npx serve .
```

Then open `http://localhost:8000`. The FFmpeg runtime (roughly a 32 MB wasm file) is already in `ffmpeg/`, so nothing else needs downloading.

## Deploying to GitHub Pages

1. Push this repository (or this directory) to the default branch (`main`) of a GitHub repository.
2. In the repository, open **Settings → Pages** and choose **Deploy from a branch**; set the branch to `main` and the folder to `/(root)`.
3. Save, wait a moment, and GitHub publishes a public URL.

## Languages and why each one

| Language | What it owns | Why this language |
|---|---|---|
| **JavaScript** (plain, no framework) | The whole pipeline: file validation, drag-and-drop handling, FFmpeg invocation, progress reporting, cancellation, download. | The page must run from any static host with no build step, so the language has to be one the browser executes directly. Keeping it framework-free means the file you read is the file that runs, and refreshing the browser is the entire dev loop. |
| **HTML + CSS** | The drop zone, format radio group, quality selector, progress bar and result panel. | Native form controls give the format and quality pickers correct semantics and keyboard behaviour for free; CSS handles the dark theme and layout without a line of JavaScript. |
| **C** (compiled to WASM, third-party) | The actual transcoding: demuxing, decoding, resampling and encoding to MP3 / WAV / AAC. | Video codecs are performance-critical native code. Compiling FFmpeg to WebAssembly is what makes local, zero-upload conversion possible at all — it is the reason this tool can promise your file never leaves the machine. |
| **Batch** | A one-line Windows launcher that opens the hosted page. | The only way to give a Windows user "double-click and it works" without shipping an executable. |

### Why transcoding runs in WASM rather than on a server

Uploading a video means trusting a stranger with the file, waiting for it to arrive, and waiting again for the result. Running FFmpeg inside the browser removes the upload entirely: the file is read locally, converted locally, and the result is written straight to disk. The 32 MB wasm core ships with the repository so nothing is downloaded at conversion time.

---

## Layout

```text
video-audio-extractor/
├── index.html              # page structure (drop zone, format picker, progress and result panels)
├── app.js                  # core logic: file validation, ffmpeg.wasm calls, progress and download
├── styles.css              # page styling
├── OpenAudioExtractor.bat  # Windows launcher (opens the GitHub Pages page)
└── ffmpeg/                 # ffmpeg.wasm 0.8.14 local runtime (includes the 32 MB wasm core)
    ├── ffmpeg.js / util.js      # @ffmpeg/ffmpeg library files
    ├── ffmpeg-core.js / .wasm   # transcoding core
    └── 814.ffmpeg.js            # version marker
```

## Developer and agent notes

- **Stack**: no build step, no dependency management — plain HTML/CSS/JS. Edit a file, refresh the browser, done.
- **The transcoding command** is assembled in `extractAudio()` inside `app.js`: `ffmpeg.exec(['-i', input, '-vn', ...encoding args, output])`.
  - MP3 → `libmp3lame` with `-b:a` (from the quality dropdown)
  - AAC → the `aac` encoder with `-b:a`
  - WAV → `pcm_s16le` (the quality selector is disabled for this format)
- **Adding an export format**: add an entry to the `formatInfo` object at the top of `app.js` and to the radiogroup in `index.html`, then handle the encoding branch in `extractAudio()`.
- **wasm loading path**: `loadFfmpeg()` resolves the `ffmpeg/` relative path against the page URL, so sub-path deployments (such as GitHub Pages project pages) also work.
- **Cancellation**: the cancel button calls `ffmpeg.terminate()` to destroy the worker and then rebuilds the instance. Note that `state.ffmpeg` is nulled out after cancelling.

## FAQ

| Problem | Explanation |
| --- | --- |
| Double-clicking `index.html` shows nothing | It must be served over HTTP (a local server or GitHub Pages) |
| Conversion is slow | ffmpeg.wasm runs single-threaded in the browser and is roughly 3–8× slower than native FFmpeg |
| Nothing happens on drag | Confirm the file is actually a video and its container is supported |
| Page shows a wasm error | The `ffmpeg/` directory is missing or incomplete — re-clone the repository |

## License

MIT. ffmpeg.wasm and the FFmpeg core follow their own licences (LGPL/GPL depending on build).

[MIT](LICENSE) © 2026 Lily Sterling
