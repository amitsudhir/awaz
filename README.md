# Awaz

**Live:** https://awaztrim.vercel.app

A private, browser-based audio silence remover. Detect quiet sections, adjust the threshold and minimum duration, preview the result and export audio locally.

## Run locally

Serve this directory with a static HTTP server, for example `python -m http.server 8000`, then open `http://localhost:8000`.

## Export

WAV is always available. Ogg/Opus, WebM/Opus and MP4/M4A are offered only when supported by the browser's MediaRecorder. The original extension is preferred when supported. Compressed exports encode in real time. MP3 and FLAC encoding are not included. Audio decoding depends on browser codec support.

## Tests

Run `node test.mjs`.

Audio stays in the browser. Silence detection is based on short-window RMS amplitude, not speech recognition. Review the result before exporting.