# Media Grab

A lightweight single-page web UI for fetching direct media URLs and connecting to a video/audio download API.

## Features
- **Direct Media Support:** Immediately downloads direct `.mp4`, `.webm`, `.mov`, `.mp3`, `.wav`, and `.m4a` links without an API.
- **Format & Quality Selector:** Choose between MP4 video (480p / 720p / 1080p) and MP3 audio-only output.
- **Configurable API Endpoint:** Switch between a public Cobalt-compatible API or your own local/self-hosted backend directly from the UI.

## Usage
1. Open `index.html` in a browser or deploy via GitHub Pages.
2. Paste a video or reel URL.
3. Select your format and quality, then click **Get Download Link**.

## Note on YouTube / Instagram / Facebook Links
Browsers generally block direct cross-origin downloads from social platforms due to CORS and platform protections. If the default public API returns an error, open **API Endpoint Settings** in the UI and point it to your own local or self-hosted `yt-dlp` backend.
