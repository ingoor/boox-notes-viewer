This is a handoff from an earlier chat. Check it against the files in this folder, then confirm the next step with me before changing anything.

## GOAL
A single-file HTML app (`boox-note-viewer.html`) that opens, views, edits and creates Onyx Boox `.note` files. It must also work in Chrome on Android.

## DECISIONS (and why)
- One self-contained HTML file with no network access. Its CSP is `default-src 'none'; script-src 'unsafe-inline'; style-src 'unsafe-inline'; img-src blob: data:`, so notes never leave the device. The app has its own ZIP reader/writer and protobuf reader/writer, draws with canvas, and uses DecompressionStream/CompressionStream.
- When saving, the app reads the saved copy back and checks it before writing. It refuses to write a file it can't read back.
- An editable PDF stores strokes as Ink annotations and typed text as FreeText/Stamp annotations. The `.note` (without `stash/`) is embedded in it under a `/BooxNoteViewer` marker, so the app can open that PDF again.
- New notes are modelled on the user's own Boox file (page 1404×1872), without account or device ID fields.

## MY REQUIREMENTS AND PREFERENCES
- Good, simple UX that works on both desktop and Android Chrome (touch, pinch zoom, phone-size layout).
- Never modify the original sample file. Test on copies and delete the copies afterwards.

## CURRENT STATUS
All of these are done and tested by round trips in a browser:
- Viewing notes.
- Editing: pen (Fountain/Ballpoint), highlight, typed text, erase, select/move/delete, undo/redo.
- Adding and deleting pages.
- Saving as `.note`, as editable PDF, as PNG, and printing.
- Redesigned toolbars: a File menu at the top left, and a bottom dock with View / Pen / Highlight / Text / Erase / Select.
- Creating a new note: File → New note (or New note on the start screen) opens a dialog with a name and paper choice (Blank / Lined / Dotted), then opens the note with the pen ready. A new note saves as `<name>.note`, without " (edited)".

The user said "works great!" after the PDF/UX/Android update.

## OPEN QUESTIONS (unconfirmed)
- Does the Boox device accept edited files, especially typed text, and newly created notes? The user should try a short test note on the device first.
- How does the app behave on a real Android device? So far it was only tested with a mobile viewport in a desktop browser.
- Can third-party PDF apps edit the annotations in the editable PDF?

## KEY FACTS
- User's device: Boox TabMiniC, page size 1404×1872.
- `.note` = ZIP containing:
  - `<noteId>/note/pb/note_info` — protobuf wrapped in field 1. Fields: 1 id, 3 modified, 6 name, 12 pageInfoMap JSON, 13 background JSON, 19 current page, 20 pageNameList, 22/23 size, 44 detached/deleted pages.
  - `shape/<page>#<uuid>#<ts>.zip` — a nested zip; each shape is protobuf field 1. Field 7 is the page-space bounding box, field 8 the matrix that holds moves.
  - `point/<page>/<page>#<uuid>#points` — big-endian: 76-byte header, 44-byte index entries, 16-byte points.
  - `pageModel/pb` and `virtual/page/pb` are wrapped in field 1; `virtual/doc/pb` is bare.
  - Page backgrounds: `template/json/<page>.template_json` and `note/templateRes/*.svg`.
  - `stash/` holds undo history.
- Main JS functions: `load(file)`, `openNote(buf)`, `buildNote()`, `buildPdf(n)`, `noteFromPdf`, `blankNote(name,paper)`, `save()`, `output(name,desc,mime,ext,make)`, `setTool(t)`, `show(i,k)`, `go(i)`, `commit(p,items)`, `dirty()`, `status()`, `say()`, `zip()`, `unzip()`.
  - Globals: `doc` (with `doc.isNew`), `note`, `cur`, `tool`, `undo`, `redo`, `sel`.
- Testing tip: serve the folder with `python -m http.server 8765 --bind 127.0.0.1` and open `http://localhost:8765/boox-note-viewer.html`. The CSP blocks `fetch`; to test a save, stub `showSaveFilePicker`.
- Sample file: `D:\Downloads\Rekem Workbook What is my next passion.note`. Read only.

## NEXT STEPS
- None pending. Possible follow-up: fix whatever the user finds when trying new or edited notes on the Boox device or on Android.

## FILES IN THE PROJECT FOLDER
- `boox-note-viewer.html` — the whole app, about 1,000 lines. It is too long to read in one go; search it or read it in sections.
- `handoff.md` — this summary.
