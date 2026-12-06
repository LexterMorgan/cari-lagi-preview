# CariLagi preview

Static HTTPS preview of CariLagi, built from commit `5733355` plus the PWA
workspace in the main project. It contains synthetic posters/photos and CC0/CC
BY fixtures only. No personal media is included.

- OCR: Tesseract.js with Indonesian data, bundled in the app shell.
- Visual search: optional, local 231 MB quantized CLIP download.
- Data: media, notes, OCR, and vectors stay in the browser's IndexedDB.
- This is a preview, not a production release. Clearing site data deletes the
  local collection.

Open the site in Safari on iPhone, use Share -> Add to Home Screen, then open
the Home Screen icon and complete setup there.
