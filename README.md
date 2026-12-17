# Awaz

A free, browser-based audio silence remover for recordings, voice notes and spoken audio. Remove long quiet sections while retaining natural pauses, without uploading your audio.

**Live:** https://awaztrim.vercel.app

## Features

- Local audio processing with no server uploads.
- Adjustable silence threshold, minimum silence duration and breathing room.
- Original and processed waveform previews with audio playback.
- Duration comparison and percentage of audio removed.
- Short fades at cut boundaries for smoother transitions.
- Editable export filename and multiple browser-supported formats.
- Responsive interface with loading indicators.

## How to use

1. Open or drag and drop an audio file (up to 150 MB).
2. Preview the original recording and adjust the silence settings.
3. Click **Detect & remove silence**.
4. Listen to the cleaned recording and adjust the settings if needed.
5. Choose an output format and filename, then export.

The default settings are -50 dB threshold, 1.2 seconds minimum silence and 0.25 seconds breathing room on each side of an internal cut. Silence detection uses RMS amplitude rather than speech recognition; always review the result before exporting.

## Audio formats

| Format | Export support |
| --- | --- |
| WAV | Always available |
| WebM / Opus | Browser-dependent |
| Ogg / Opus | Browser-dependent |
| MP4 / M4A | Browser-dependent |

The original format is preferred when supported; otherwise WAV is selected. Compressed exports encode in real time, so keep the tab open. MP3 and FLAC export are not included. Input decoding depends on browser codec support.

## Run locally

```bash
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

Built with HTML, CSS, JavaScript, Canvas and the Web Audio API.

## Tests

```bash
node test.mjs
```
