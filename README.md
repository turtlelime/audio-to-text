# Free Audio to Text — Reel Subtitles | Turtlelime

Browser-based speech-to-text tool by Turtlelime. Upload audio (MP3/WAV/M4A/OGG/WebM)
or record from the microphone, get editable text plus downloadable `.txt` and
`.srt` subtitle files for Reels/videos. Audio never leaves the user's device.

## How it works

- Single static page (`index.html`), no build step, no server.
- Speech recognition: OpenAI **Whisper Tiny** running in the browser via
  **Transformers.js** (`@huggingface/transformers@3.7.5`, pinned jsDelivr CDN)
  with ONNX Runtime Web (WASM).
  - English: `Xenova/whisper-tiny.en`
  - Hindi / Gujarati / auto-detect: `Xenova/whisper-tiny` (multilingual)
  - Quantized `q8` weights: **about 40 MB download per model**, first use only,
    then cached by the browser. Switching language family downloads the other
    model once too.
- Audio is decoded with Web Audio and resampled to 16 kHz mono in-page.
- Timestamps come from Whisper chunk timestamps (`return_timestamps: true`)
  and are written as a standard `.srt` file.

## Test locally

```sh
cd ~/workspace/turtlelime/audio-to-text
python3 -m http.server 8766
# open http://localhost:8766/ — upload a short clear-speech clip or record,
# press "Make Text & Subtitles", then copy / download .txt / .srt
```

Note: microphone recording needs HTTPS or localhost (browser rule).

## Limits (honest)

- Whisper **Tiny** is the smallest model: fast and light, but accuracy is
  draft-level. English is best; Hindi/Gujarati from the tiny multilingual
  model will have mistakes — always check before publishing.
- First run needs internet for the ~40 MB model; not fully offline.
- Long audio works via 30-second chunking but is slow on phones; short Reel
  clips (under a few minutes) are the sweet spot.
- No speaker separation, no punctuation guarantee, background noise/music
  reduces accuracy.
- Video files are not accepted directly — extract audio first (a future
  version could decode video audio tracks).

## Licences

- Whisper model/code: OpenAI, MIT — see `licenses/WHISPER-MIT.txt`.
  Browser ONNX conversion by Xenova (Hugging Face repo metadata: Apache-2.0).
- Transformers.js: Hugging Face, Apache-2.0 —
  see `licenses/TRANSFORMERS-JS-APACHE-2.0.txt`.
- Attribution summary in `NOTICE.txt`. Turtlelime name/logo/mascot are
  Turtlelime's own; do not present Whisper/Transformers.js branding as ours.

## Publishing (after Tirth approves)

1. Create public repo `turtlelime/audio-to-text`, push this folder, enable
   GitHub Pages (main/root) → https://turtlelime.github.io/audio-to-text/
2. Verify live in a real browser: upload clip → text → .srt download,
   and mic recording (HTTPS).
3. Add to the 20-tools index; show Tirth the post design first; caption must
   carry the working tool link + only the 5 signature hashtags.
