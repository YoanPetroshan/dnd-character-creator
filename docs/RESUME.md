# Resume here (state at 2026-12-03)

The local checkout was deleted after this snapshot. Everything needed lives on GitHub.

## Get it back

```bash
git clone https://github.com/YoanPetroshan/dnd-character-creator.git
cd dnd-character-creator
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt -r server/requirements.txt -r server/requirements-dev.txt
cd frontend && npm install && cd ..
```

Run: backend `cd server && ../.venv/bin/python app.py`, frontend `cd frontend && npm run dev`
(iPhone on LAN: `HOST=0.0.0.0` for the backend and `npm run dev:lan`).
Offline bundle / Pyodide: `scripts/build_offline.py` (fills the git-ignored `frontend/public/pyodide/`).
Live site: https://yoanpetroshan.github.io/dnd-character-creator/ (GitHub Pages, workflow `pages.yml`;
if a deploy hangs, `gh workflow run pages.yml`).

Private extras (D&D Beyond reference PDFs, owner's iPhone screenshots, audit notes, Claude's
memory notes with every owner decision): private repo `YoanPetroshan/dnd-reference`.
Never commit those files here — this repo is public.

## Where things stand

- `main` = all work, pushed. Branches `design-l` and `design-l-sheet` are already merged into main.
- Latest program: DESIGN-L (cognitive-load redesign, `docs/DESIGN-L-AUDIT.md`) and the character
  sheet made one to one with the D&D Beyond sheet (`docs/SHEET-DDB-SPEC*.md`), slices S1–S5 done.
- Bulgarian translations of spells, species, items, feats, choice texts and tier-1 class features are
  in `server/data/i18n/bg/`. Owner review lists: `docs/BG-UNSURE*.md`, `docs/BG-STUCK.md`.

## Open items

Sheet (DESIGN-L):
- tab contents one to one: CAST buttons, spell slot boxes, inventory ACTIVE column, full feature texts
- phone section interiors (attack row height, pinned skills)
- rests / settings buttons on the sheet; dice roller (owner: later)
- check on a real iPhone; Unarmed Strike side panel returns 404 (older bug)
- PDF export to match the D&D Beyond PDF (font, alignment, full ability names)

Translation (deferred): tier 2/3 subclass features (TCE/XGE/FRHoF and others), background features,
species trait list items.

Rules backlog: rate limiting/auth (D-7), innate-spell use tracking, 2014 Metamagic costs, a few
species/subclass edge cases — see `docs/superpowers/specs/ARCHITECTURE-CURRENT-STATE.md` ("Known gaps").

## How the owner likes to work

Answers in short Bulgarian; logic before design; plan big steps first, then work autonomously and
ask only when a rule cannot be settled from the book or data; run the full test suites before
reporting; push / merge only on the owner's word.
