# Mind Harvest

App ID: `/vr-mind-harvest` (manifest id, never change it)

Personal notes app: folders → subfolders → chats (text, photos, audio), each folder with a default **Organizar** chat.
Installable PWA served by GitHub Pages; data lives on the device (IndexedDB) and syncs to the private repo
`victorreyesgit/app-backups` under `mind-harvest/` (`backup.json` + `media/`).

## Files
- `index.html` – the whole app
- `backup.js` – shared cloud backup module (same file as in the other apps; this version adds optional two-way `merge` and `files`)
- `service-worker.js` – offline copy; bump `CACHE` when `index.html` or `backup.js` change
- `manifest.json`, icons

## Features
- Quick capture on the home screen (note / photo / audio → Organizar)
- WhatsApp-style chats: live *bold* / _italic_ / ~strike~ / `code` / lists, reply (swipe right), move (swipe left), pin, edit
- Search across text and audio transcripts, reorder and move folders/chats, 30-day trash, audio at 1× / 1.5× / 2×
- Transcription (Spanish / English): on-device Whisper (transformers.js, model downloaded once per device) or Groq's free Whisper API

## Licences of what it loads at runtime
- Whisper models: MIT (OpenAI) · transformers.js: Apache-2.0 · ONNX Runtime Web: MIT
