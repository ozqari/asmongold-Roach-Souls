# Roach Souls — Development Plan (Perchance generator)

This generator is a **document viewer/loader** for the Roach Souls development
plan. The plan itself is exported from three livestream transcripts in which
the streamer plans the game while also talking about / testing other things.
Only the Roach Souls material was kept; everything else is listed as excluded
in `src/plan/sources.md`.

## Layout

```
index.html                  Loader + preview page (this is what visitors see)
main.pjs                    $meta title/description only; no lists are used
src/
  01.txt                    Livestream transcript 1 (art direction, story, ending)
  02.txt                    Livestream transcript 2 (Level 1, story restatement, bosses)
  03.txt                    Livestream transcript 3 (house/10-levels planning; rest is other games)
  README.md                 This file
  plan/
    plan.json               Loader manifest: title, subtitles, section list, highlights
    00-overview.md          Premise, pillars, at-a-glance
    01-story-and-dialogue.md
    02-opening-and-ending.md
    03-world-and-levels.md
    04-enemies-and-bosses.md
    05-combat-and-mechanics.md
    06-art-audio-and-ui.md
    07-production-plan-and-open-questions.md
    sources.md              Timestamp index, provenance rules, excluded content
    roach-souls-full-plan.md  All sections concatenated (download/print copy)
```

## How the page works

`index.html` is a self-contained loader (no external libraries):

1. On load it fetches `src/plan/plan.json`.
2. The sidebar is built from `manifest.sections`; clicking a section fetches
   that `src/plan/*.md` file (cached after first load) and renders it with a
   small built-in Markdown renderer (headings, lists, blockquotes, tables,
   bold/italic/code).
3. **Search** loads every section once, then matches across all of them and
   shows snippet cards that jump to the matching section.
4. **All sections** renders the whole plan continuously; **Print / PDF** uses
   that view with print CSS.
5. **Download** links to `src/plan/roach-souls-full-plan.md`.

If the plan files fail to load (e.g. an in-app browser that cannot serve
`src/` files for an unsaved generator), the page shows an error box saying so
instead of a blank screen.

## Editing the plan

- Edit the section files in `src/plan/` directly — the preview picks changes
  up on refresh. Add a new section by: writing `src/plan/NN-name.md`, adding
  an entry to `sections` in `plan.json`, and re-concatenating the combined
  file (sections in manifest order, joined with `---` separators, under a
  `# Roach Souls — Full Development Plan (combined export)` heading).
- Keep the provenance rules from `sources.md`:
  - timestamp every claim back to `01.txt` / `02.txt` / `03.txt`;
  - label status as **Locked / Planned / Tentative / AI proposal / Evolved / Open**;
  - do not promote AI-assistant or chat lines on stream to canon, and do not
    invent details the transcripts don't contain — record gaps in
    `07-production-plan-and-open-questions.md` instead.

## Key facts (one-screen summary)

- 3D Dark Souls-style game as a pantry-born roach; **10 levels**, one per
  spot/room of a house; Unreal Engine 5 + Blender, Blueprints prototype.
- Tutorial = fighting your 3 brothers at the pantry door (unarmed → mandible
  weapon → burning cigarette/fire magic → crippled elder, spared; mother gives
  his carapace as shield + father's needle).
- Death by a sharp attack snips you in half: continue at 20% health until
  repaired. No stamina bar. Parry from the start, **block unlocks halfway**
  as you age; flutter/double-jump unlocks around Level 3–4.
- Final encounter is the streamer himself (scissors/knife): survive to earn
  respect and be carried outside. Epilogue: family, then the unbeatable
  pigeon devours you over the credits — your son fleeing into the house
  becomes the next cycle's older brother (**New Game+ cycle**).
- Biggest unwritten beat: **who killed the father** is never named in the
  transcripts (see open questions in `07-…md`).

## Excluded on purpose

Roach Raid (browser wave shooter test), the Kai dog slap game, the
streamer-class survivors-like brainstorm, and the mech-game hypothetical all
appear in the transcripts but are **not** Roach Souls. Reasons and timestamps
are listed in `src/plan/sources.md`.
