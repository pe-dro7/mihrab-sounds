# Mihrab Sounds Catalog

Adhan audio catalog and sound assets for **Mihrab: Prayer Times and Azan**.

## Repository Structure
- `muezzins.json`: Main catalog index read by the app.
- `audio/regular/`: Standard adhan `.mp3` files.
- `audio/fajr/`: Optional Fajr-specific adhan `.mp3` files.
- `audio/preview/`: Optional short preview `.mp3` clips.

## Audio Guidelines
- Format: **MP3** (`64–96 kbps`, `44.1 kHz`).
- Naming: lowercase English letters, numbers, and underscores only (no spaces or Arabic characters), e.g., `makkah_ali_mulla.mp3`.

## Adding a New Muezzin
1. Upload the `.mp3` file into `audio/regular/` (and `audio/fajr/` if applicable).
2. Add the muezzin entry to `muezzins.json` with a unique permanent `id`.
3. Increment `catalogVersion` and update `updatedAt`.
