# 06 · Art, Audio & UI

## Art direction (**Locked** core, iterated heavily in stream 1)

### Fidelity & style target

- Overall graphical complexity target: "somewhere between a four and a seven"
  on a 10-point fidelity scale (`01.txt · 02:01`).
- Three candidate styles were boarded and compared on the same shot
  (PS2/PS3-Bloodborne register; original 2011 Dark Souls, *not* the remaster;
  Another Crab's Treasure-like cartoon). **Winner: the 2011-Dark-Souls direction**
  — but immediately **downscaled**: "the graphics fidelity is too high… make it
  look like early 2007… somewhere between that range… vintage/old-school
  without actually being one" (`01.txt · 07:02–07:38`). Later calibration target:
  a **~2009 look** — lower-poly, flatter lighting, *but UI stays designed, not
  crisp* (see UI below) (`01.txt · 07:45`).
- Pixel-density references for the final pass: same frame rendered at three
  pixelisation levels "mixture between Donkey Kong 64, Banjo-Kazooie, Super
  Mario 64, Ocarina of Time and Twilight Princess" (`01.txt · 32:47`). He picks
  the middle/"second" register; the assistant's pick of the middle frame agrees
  (`01.txt · 41:38`).
- **The signature juxtaposition (Locked):** models and environment are chunky,
  low-poly and visibly pixelated, while **lighting is high-quality** — "the only
  thing that I want to remain as high poly is the lighting effects… high grade
  Unreal 5 lumen lighting" (`01.txt · 16:18`). Implementation note from the AI's
  build plan: tiny (~128²) colour textures with nearest filtering, lighting at
  full resolution (`01.txt · 48:42`).
- Mood words that must hold: **dark gothic fantasy, brutal, dreary, scary,
  messy, depressing, "dank"** — Blighttown is the repeated touchstone
  (`01.txt · 06:44`, `1:53:32`; `02.txt · 17:32`). A viewer-suggested
  "aura" framing he adopts: "ruined cathedral at roach scale with huge
  silhouettes and light catching broken edges, then deep darkness"
  (`02.txt · 24:28`).
- Rejected directions: purely black-and-white (too omnipresent), bright cartoon
  (Another Crab's Treasure register), and the fancy "Drain Widow" boss
  treatment (too Persona, too stylised — `01.txt · 11:14`).

### Colour & lighting numbers (as stated)

- **~80% desaturation** (100% B&W minus 20): muted **earth tones** — browns,
  greens, grays, rust/oranges — "extremely dark and hard to visualize"
  (`01.txt · 14:13–14:44`). Sampler sources named: jar glass, wood, tin
  (`01.txt · 16:01`).
- **Key light:** not moonlight-blue but a **dark, strong, warm yellow** "like
  you'd see from a magazine advertisement from the '80s or '90s around
  Christmas time" (`01.txt · 18:08`). Room brightness cut by roughly **60%**
  from the bright pass; the result should be "almost black with warm golden
  light from the door" (`01.txt · 19:52`, `18:33`).
- **One god ray, not many (Locked correction).** Multiple visible rays read as
  unnatural because there is only **one light in the kitchen**: a single beam
  aligned with the door gap, falling from the top of the cabinets into the
  arena (`01.txt · 1:55:08`). Earlier "multiple god rays" phrasing is superseded.
- **Light through the seam:** warm light leaks through the centre seam between
  the shut and the ajar door, pooling mainly near the door; spawn stays
  extremely dark (`01.txt · 1:40:39`).
- **Dust:** a **handful** of slow dust motes drifting in/out of the beam,
  catching the yellow light and fading into shadow — signals dirtness; anything
  swarming/sparkly is wrong (`01.txt · 1:41:33`, `2:05:14`).
- **Pantry is lit from above:** kitchen ceiling light comes down at almost
  90°, bounces off the **tile floor**, and leaks into the slightly-open pantry
  (`01.txt · 1:22:41`). Lumen tile-bounce is the intended technique
  (`01.txt · 1:41:54`).
- **Level-1 global darkness (stream 2):** bright overheads, a visible "sun"
  picture/window and candle trails are all rejected; the level must be "way,
  way darker… more depressing" with debris, cracked tiles and blood at floor
  level kept (`02.txt · 56:57–58:14`). Landings must still read in the gloom
  (viewpoint checks at exit / halfway / counter — AI build note,
  `02.txt · 43:01`).

### Character model spec (player roach)

From the long concept-art iteration in stream 1 — treat as the model brief:

- **Six legs, all visible**; four walking + two forelimbs carrying gear
  (see mechanics). He flags every four-legged render as wrong
  (`01.txt · 43:12`).
- **Shield (left foreleg, wrist centred on the shield):** a **mature roach's
  carapace** — about **70% of a shell**, edges **frayed**, **cracked on one
  side**, broken/gnawed off a dead roach, **asymmetrical and torn**, twine
  repairs noted in one pass (`01.txt · 20:04`, `21:43`, `23:24`). Must be
  edge-shaded so it doesn't look pasted-on/2D (`01.txt · 27:38`).
  - Explicitly **not** a bottle cap as the player's shield ("Make the shield a
    piece of trash like a bottle cap" → "No, it will not", `01.txt · 1:31:39`;
    bottle caps belong to the sink-spider concept/AI proposal and to floor
    dressing).
- **Weapon (right foreleg):** the **needle, point forward** toward the light —
  "facing forward towards the light" is a recurring composition requirement
  (`01.txt · 20:21`).
- **Wings:** large, more stylised, reaching toward the tail, folded over the
  body when idle; low-poly/low-res like the body (`01.txt · 30:50`, `42:40`).
  (Double-jump = wing flap, later unlock.)
- **Antennae:** must read in silhouette; **antenna physics/twitch** is wanted
  but deferred ("I'll look at it later", `01.txt · 1:53:03`, `1:52:15`).
- **Subtle life:** all roaches should move subtly "as if they're alive"
  (viewer idea he endorses, `01.txt · 2:50:31`).
- **Elders vs young:** brighter when hatched, larger/darker with age (oldest
  brother model in story file).

### The scarf saga (unresolved — both states recorded)

- Concept art: a **wind-blown scarf** is the hero image ("aura farms pretty
  hard", `01.txt · 45:51`). Variants boarded: scarf blown by wind, scarf resting
  across the wings, and a surprise variant — a **stitched hood with antenna
  openings**, which he likes ("The hood slaps", `01.txt · 46:13`).
- Narrative ruling: the scarf is **not** a hand-me-down from his dad (chat
  theory rejected, `01.txt · 36:43`).
- Gameplay ruling (later, **Locked for prototype**): **scarf removed** from the
  playable model — in motion it gets "in the way", flow/speed wrong, clipping
  on turns (`01.txt · 1:29:35`, `1:30:42`). Wings-only is the current playable
  look; the scarf may return as a **separate model** (his compromise, to avoid
  hood/scarf overlap clipping like bad WoW helmets, `01.txt · 47:01`) — **Open**.

## UI (**Planned direction**, specifics mostly AI proposals)

- **Immersive, narrative-built UI (Locked):** UI must *not* be "crisp" or a
  plain Dark Souls menu; menus/HUD should be built into the fiction and art
  direction. References he names: **Queen's Domain, Morrowind, Myst, the
  original Alan Wake, Persona, Metaphor** — games where "the menus and the UI
  itself is part of the artistic design" (`01.txt · 07:50–09:03`).
- His caution: the Persona-flavoured boss treatment went too far stylised —
  narrative design, yes; loud UI theatre, no (`01.txt · 11:14`).
- **AI proposals on stream (not his decisions):** HUD as a "brooch/roach's field
  journal made of scraps and notes"; health shown on the scarf, stamina on the
  wing, boss health braided into the spider's web (`01.txt · 09:12–10:35`).
  Useful as recorded options; **not canon** — and note the scarf/stamina halves
  collide with his no-stamina and no-scarf-in-play rulings.
- Inventory/swap screen: acknowledged as needed ("change that… that's going to
  be an inventory screen") but explicitly **not designed yet**
  (`01.txt · 1:59:33`).

## Audio & music

- **Mostly low ambient (Locked direction):** "in the majority of the music I
  want low ambient music that almost isn't even [there]… doesn't have anything
  going on" (`02.txt · 31:20`). Music varies by level; **each boss gets
  different music** (`02.txt · 31:48`).
- **Sound effects are late-stage:** started only after the playable beginning
  works — "way, way, way later on… one step at a time" (`01.txt · 1:34:48`).
  No SFX list is specified in the transcripts.
- **The ending song:** during the pigeon cinematic he plays a specific song
  clip on stream (the "pigeon KFC song", `02.txt · 1:14:09`) and wants that
  track playing, in slow motion, over the nest/credits sequence
  (`01.txt · 2:28:07`). The track's identity/rights are a production question
  (see `07-production-plan-and-open-questions.md`); the *function* is locked:
  happy chirping pigeons + celebratory song against the player's death.
- Explicitly **not** Roach Souls: the 16-bit SNES-style soundtrack discussion
  in stream 3 belongs to the separate Roach Raid test game (`03.txt · 11:40`).

## Dialogue presentation

Voices preferred if workable, text otherwise (**Open**) — details in
`01-story-and-dialogue.md`.
