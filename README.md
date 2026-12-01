# Mind Harvest

App ID: `/vr-mind-harvest` (manifest id, never change it)

Personal notes app: an **Organizar** inbox plus **topics** (WhatsApp-style chats). Inside a topic, swiping a message left
puts it in one **subtopic**; subtopics are filters shown as chips above the chat (the message stays in "Todos").
Installable PWA served by GitHub Pages; data lives on the device (IndexedDB) and syncs to the private repo
`victorreyesgit/app-backups` under `mind-harvest/` (`backup.json` + `media/`).

## Files
- `index.html` – the whole app
- `backup.js` – shared cloud backup module (same file as in the other apps; this version adds optional two-way `merge` and `files`)
- `service-worker.js` – offline copy; bump `CACHE` when `index.html` or `backup.js` change
- `manifest.json`, icons

## Features
- Lists as a second kind of topic: accordion sections with big titles, nested lines marked by level symbols (square, star, hexagon…), swipe → / ← to change level, "Convertir en checklist" with strike-through and "Desmarcar todo"
- Quick capture on the home screen (note / instant photo / audio / file → Organizar)
- Organizar: swipe left to move a message to a topic
- Topics: swipe left = subtopic (one per message), swipe right = reply; writing inside a subtopic files the message there
- Text with live *bold* / _italic_ / ~strike~ / `code` / lists; audio with an editable title and 1× / 1.5× / 2×; files up to 20 MB
- In-app camera: the shutter sends the photo at once (falls back to the system camera)
- Search across text, audio titles and file names; reorder topics; 30-day trash; two-way sync between devices
