# Cletus backup (2026-12-10)

A frozen copy of Cletus, the level 3 Human Archfey Warlock for Curse of Strahd, and his companion app.

| File | What it is |
|---|---|
| `cletus-app.html` | The Cletus Companion app source (version 7, live at https://claude.ai/artifact/8Tq4RLS9EyH3VbSmFpQBxG) |
| `cletus-live-data.json` | His saved state exported from the app's private storage on 2026-12-10 (HP, slots, inventory, coins, choices) |
| `cletus-seed.json` | His starting level 3 build, as first loaded into the app |
| `cletus-sheet.html` / `cletus-sheet.pdf` | The printable level 3 character sheet |
| `warlock-texan-logger.md` | Build notes: every decision and the backstory |

No journal notes had been saved in the app at backup time.

## Restoring
- **Into the app:** Cletus tab, Sheet, Backup card, "Restore backup", and pick `cletus-live-data.json`.
- **The app itself:** the live artifact keeps working. If it is ever lost, `cletus-app.html` can be republished as a new artifact and the data restored as above.

The working copies in `app/` and `characters/` stay where they are; this folder is the snapshot.
