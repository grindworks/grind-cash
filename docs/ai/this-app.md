# Cash: details

Values, formats, past faults and reasons for this product. `AGENTS.md` is what to follow; open the part you need before working in its area.

## 1. Stack

- Vanilla JavaScript, no frontend framework.
- Wasm SQLite (`sql.js`): the database lives in memory. Manage memory explicitly (`stmt.free()`, `db.close()` before re-instantiating) to prevent leaks.
- Tailwind CSS v4.3.1. `./build.sh` (or `npm run build`, which runs it) downloads the standalone binary for the current OS on first run and checks its pinned SHA-256. The binary is git-ignored. npm is a development tool only (Prettier); nothing from `node_modules` ships.

## 2. Data and files

- Name (owner, 2026-12-08): the app is shown as **Cash**, like Money, People and QR Coder. Internal identifiers keep the old name and never change: `DB_NAME = 'GrindCashDB'` (the IndexedDB draft store; renaming it loses users' drafts), the `grindcash-` prefix of `CACHE_NAME` in `sw.js`, the `.cash` extension, the `GRINDEN2` format, the `/tools/cash/` URL and the repository name.
- Locked records: an exported record (`is_exported`) is locked; check it as the PWA rules (`pwa.md`) say.
- Files: SQLite databases opened as `.cash` or `.grind` (`manifest.json` file handlers).

## 3. UI

- Look, top bar, shortcuts, toasts, dialogs, wording and languages follow the UI section of the PWA rules (`pwa.md`). Do not restate them here; add only what differs.
- Product-specific top-bar controls: UI language, dictionary and base currency selectors, placed before the file password field.
- UI languages: English, Japanese, German, French, Spanish and Italian, in `lang/`, for overseas users. Do not add or drop a language without asking.

## 4. Known gaps against the PWA rules (`pwa.md`)

- Japanese outside `lang/`: the default Japanese account dictionaries and CSV header/date patterns in `main.js` (data, not UI strings), and the `lang="ja"` SEO text in the `<noscript>` block of `index.html`.

## Opening, saving and the kept backup

- Opening a file replaces the open one only after the new file proves readable: a plain `records` table with integer ids, and settings that load. On any failure the open file, its name and its password stay.
- The field being edited is committed to the old file first, and the old rows are removed before the new ones are drawn, because row ids repeat across files.
- Text typed into an add row but not added keeps the file marked as unsaved after a save, with a message.
- A backup the user chose to keep at startup (`keepStoredDraft`) survives opening and saving files. Only a newer backup replaces it.
- A file changed outside the window since it was opened or saved (size or time differs) asks before it is overwritten.
- A save writes to the file that was open when it started, even if a dialog waits in between.
- CSV import: the date order (day/month or month/day) is decided for the whole column; the user is asked when every row fits both, and a column that mixes them is refused. Rows without a date are skipped and counted. A saved preset also sets the encoding.
