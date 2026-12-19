# 07 · Production Plan & Open Questions

## Tools & pipeline (as used during the streams)

- **Unreal Engine 5** (downloaded and installed during stream 1,
  `01.txt · 00:03`) and **Blender 5.3** (`01.txt · 04:50`).
- **Blueprints-first prototype:** at stream-1 time there was no C++ compiler /
  Windows SDK on the machine, and the AI's ruling (accepted) is that none is
  needed for the Blueprint prototype — it "won't speed up Blender or make the
  visuals better"; C++ only matters for custom engine code/plugins later
  (`01.txt · 51:10`). He installs Visual Studio anyway during the stream.
- **Concept-art → 3D pipeline (the stream-1 method):** lock a colour-correct
  concept frame first (it becomes the visual reference the modelling is built
  from — "reverse engineer every individual colour frame… to inform [the 3D]",
  `01.txt · 27:17`), then:
  1. Sketch missing sides from the reference frame so the model connects.
  2. Third-person Blueprint template; block out the pantry with simple shapes;
     place camera.
  3. Model the roach in Blender: six limbs, flat/simple faces, cracked shield
     left, needle right, striped/larger wings, scarf as separate piece.
  4. Pixel look via tiny colour textures (~128², nearest filtering) with
     lighting kept full-resolution.
  5. Rig each leg; idle/walk/run cycles; scarf sweep/ripple animation.
  6. Export FBX → Unreal; swap into the template character; BlendSpace for
     locomotion.
  7. Golden/amber backlight via **Lumen with manual exposure**; playtest one
     aisle and compare against the still. (AI's step list, stream-1,
     `01.txt · 48:37` — adopted as the working method.)
- **4 walking legs + 2 forelegs** rig split so the forelegs can carry
  needle/shield while feet stay planted (`01.txt · 52:47`, build note).
- **Performance target:** 60 fps in Unreal (`02.txt · 36:57`); render-resolution
  comparisons were run (150% render res stayed in the 60 fps budget on four
  maps but cost more GPU; one pantry frame ran long in both versions — so
  "perfectly steady 60" was *not* claimed, `02.txt · 39:57`). Pixel textures had
  no lower-res variants; changing them means new assets (out of scope at that
  point) (`02.txt · 31:00`).
- **Debug panel (Planned production tool):** in-game sliders for move speed,
  camera distance, light/dust, tuned live instead of re-prompting
  (`02.txt · 1:29:40`; `01.txt · 2:07:35`).

## Prototype state at end of the streams (production facts, not design)

- Stream 1 ends with a playable pantry movement model ("Amber's Scuttle",
  renamed to **Roach Souls** on his instruction at the very end,
  `01.txt · 2:54:52`): WASD/shift/camera/reset verified in Unreal; scarf
  removed; three brothers staged (unarmed, cigarette, large broken-wing elder
  + a shadow-test roach hidden behind a jar); alternating punches added.
- Stream 2 adds the Level-1 kitchen climb (pantry floor → counter) with the
  five-enemy roster, checkpoints/ledges, parry + lunge + swing, and the
  grasshopper boss granting the halberd — all reported through simulated-input
  and in-editor tests with the recurring caveat that **full live combat
  playthrough verification was still pending** at stream end
  (`02.txt · 21:26`, `42:29`).
- Scale passes applied: pantry/props enlarged to cathedral feel, then
  re-anchored to real-life oven/counter dimensions with the counter ≈24
  roach-lengths overhead (see `03-world-and-levels.md`).
- These are *build-log* facts from the streams. They show the pipeline works;
  they are not additional design canon.

## Release intent (**Planned/Tentative**)

- **Full game, not a demo** (`01.txt · 1:26:24`), 10 levels with bosses
  (`01.txt · 1:26:38`).
- **Free in the browser** for everybody ("when I finish the game, I will put
  it out on a browser for free… It's not… on Steam or trying to sell this
  thing", `03.txt · 42:58`). Reason given: he would feel guilty asking people
  to download an executable without knowing the cybersecurity constraints,
  whereas a browser build isn't an executable on their machine
  (`03.txt · 43:38`). Stream-3 discussion of Steam verification is left
  open ("I'll look into that more").
- Timeline claims on stream (2–3 days to a "perfect" game, `03.txt · 42:26`)
  are streamer optimism, recorded here as intent, not as a schedule.
- **No multiplayer** is stated anywhere for Roach Souls; the "no co-op with
  another human" line (`01.txt · 18:46`) is aimed at the Roach Raid test, but
  no multiplayer feature is ever proposed for Roach Souls itself (summons are
  NPC helpers). Treat multiplayer as out of scope unless he says otherwise.

## Open questions & contradictions (the honest backlog)

Design questions the transcripts leave open — listed so they can be decided
deliberately rather than filled in by assumption:

1. **Who killed the father?** Withheld on purpose ("you find out… after the
   game's over", `01.txt · 36:34`) but never named. The killer's identity is
   the single biggest unwritten story beat. Candidates are never floated by
   name on stream — do not assume pigeon/streamer/cat.
2. **Intro movie or not?** No-intro spawn vs <5-minute dark-anime intro
   (Berserk/Hellsing register) — both still live (`02.txt · 45:30`).
3. **Helmet of details — dialogue delivery:** voiced lines vs text boxes
   (`01.txt · 2:38:20`).
4. **Block unlock timing:** "at the end" (early note) vs **halfway**
   (twice-restated). Halfway is the working intent.
5. **Wing unlock timing:** garbled stream-2 line ("get that at the
   beginning") vs stream-2's own "no double jump in Level 1" and stream 3's
   L3/L4 unlock. Working intent: landing-flutter animation early, full
   flutter/double-jump at L3/L4.
6. **Fire-magic hand-off:** does the player take Brother 2's cigarette as a
   weapon, or learn a charged fireball spell? Both phrasings appear
   (`01.txt · 37:31`; `02.txt · 1:12:05`).
7. **Rat-tail branch:** exact consequence of cutting the first rat's tail
   ("fight the tail separately rather than during the attic fight" —
   ambiguous whether the tail fight replaces part of or adds to the attic
   fight, `02.txt · 35:46`).
8. **Epilogue survivor wording:** wife+son flee into the house (stream 1,
   detailed) vs "your mother goes inside" (stream 2 slip, `02.txt · 1:15:11`).
9. **Scarf/hood final form:** removed from playable prototype; return as
   separate model, hood variant, or concept-only — undecided.
10. **Camera lock:** top-down vs over-shoulder still being weighed
    (`03.txt · 26:53`); current builds are third-person with a no-flip-up rule.
11. **Level/boss total order:** only Grasshopper (#1) and Red Wasp (#2) are
    numbered; sink spider, rat ×2, snake, cat, lizard (third-to-last),
    streamer (final) are placed by fragment only. Levels 5–9 identities are
    largely unwritten.
12. **Repair-by-damage condition** for the snipped body (boss-kill repair is
    stated; the damage condition sentence was interrupted, `03.txt · 24:21`).
13. **Speed-penalty figure:** −80% speed is stated once (`01.txt · 01:05`);
    never restated or tuned on stream.
14. **Checkpoint/respawn contract:** anti-teleport ruling is clear; the actual
    respawn point/conditions are not designed on stream.
15. **Healing item:** none designed (Estus mention is a viewer joke he laughs
    off).
16. **Ending song rights/identity:** the cinematic wants his showcased
    pigeon-song clip; licensing/replacement is a production task
    (`01.txt · 2:28:07`; `02.txt · 1:14:09`).
17. **Final-encounter specifics:** how long the streamer fight lasts, exact
    respect trigger, and whether the player ever *can* be cut in half there
    (the snip system presumably applies) are undesigned.
18. **Credits content:** viewer-credit idea endorsed in passing only
    (`02.txt · 1:14:38`).

## Contradiction policy used in this export

Later, repeated statements override earlier one-off notes and are marked
**Evolved**; one-off numbers are kept with their single timestamp; AI-assistant
and chat lines are labelled and never promoted to canon. Where he agrees with a
viewer in the moment ("that's happening", "good idea"), the item is marked
**Tentative** (adopted, undesigned) rather than Locked.
