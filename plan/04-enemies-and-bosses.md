# 04 · Enemies & Bosses

## Enemy design rules (**Locked**)

1. **Every NPC has its own unique damage type.** "Every NPC in the game is going
   to have its own unique type of damage… it's not like you fight harder
   versions of the same NPC — you fight new NPCs. Because every NPC has its own
   set baseline of how hard and easy it is to kill."
   (`01.txt · 2:17:51–2:18:11`)
2. **No cloned reskins.** Progression is new *kinds* of enemy, not scaled copies.
3. **Trash mobs vs bosses are distinct tiers.** He explicitly sorts: wasp is a
   boss (not a trash mob); ants are standard enemies; centipede is undecided
   because "they're just dangerous" (`01.txt · 2:16:28`).
4. Roster breadth over depth: multiple enemy types per area, placed "at
   convenient spaces that make it interesting" (`02.txt · 13:04`), with
   platforming interleaved.
5. Rejected: **moth** ("Doesn't do anything", `01.txt · 2:17:07`); a **silverfish**
   as a kitchen-floor enemy ("can't do anything", `02.txt · 11:11`); a **house
   centipede** as a regular enemy ("way too big — a house centipede is like a
   boss", `02.txt · 11:26`) — centipedes are reserved for optional bosses.

## Level 1 roster (kitchen floor → counter) — five enemy types (**Locked** set)

Briefed at `02.txt · 10:28–15:54` and confirmed in the build updates
("pantry floor start and left wall climb are playable. Ants and flies are in.
Roly polies are partly hooked up… five enemy types",
`02.txt · 17:00–18:13`):

1. **Small ant** — less health, less damage (`02.txt · 10:42`).
2. **Big ant / mega ant** — more health, more damage. Ants in general are confirmed
   as a multi-size family ("minor ants and mega ants", `03.txt · 36:19`).
3. **Fly** — small flying enemies that swoop down from the air to attack; pattern
   referenced to Valheim's Deathsquito but with **low damage** because "they're
   flies" (`02.txt · 11:41`). (Prototype note: fly damage felt low in testing,
   `02.txt · 21:28` — balance TBD.)
4. **Roly-poly (roller)** — balls up and **rolls at you; hit it before it hits
   you**; pattern referenced to the Dark Souls rolling-skeleton "death wheels"
   (`02.txt · 14:53`). Viewer adds a Blanka (Street Fighter) roll flavour
   (`02.txt · 16:29` — unadopted detail).
5. **Roly-poly (clubber)** — a **big** roly-poly walking on two or four legs
   carrying a **small stick like a mace/club**, swinging slower and harder;
   pattern referenced to the Dark Souls 2 mace-turtles (`02.txt · 15:28`).

Briefing aside — he first asks the AI to invent the third kitchen-floor monster;
the fly is his own pick after rejecting silverfish and house centipede
(`02.txt · 11:08–11:44`). The roly-polies come from a chat suggestion he adopts
and splits into two kinds (`02.txt · 14:50–15:54`). Both are now part of the
Level-1 roster; provenance noted because this plan distinguishes his calls from
adopted suggestions.

## Tutorial "bosses": the three brothers

Full story roles in `01-story-and-dialogue.md`. Combat identities:

| Brother | Weapon / state | Teaches / yields |
|---|---|---|
| 1st (same-age) | Unarmed vs unarmed | Basic punches; kill → **mandible two-handed weapon** (leg pulled off) |
| 2nd (same-age) | Still-burning cigarette butt, two-handed bayonet/lance thrusts, small ember glow at ash tip | Fire/"magic" damage; charged fireball at range (stream-2 restatement) |
| 3rd (oldest) | Crippled: 2–3 legs left, one wing broken, ~50% larger, almost black; huge health pool, near-no offence | The spare-him beat; mother executes him → **carapace shield** + **father's needle** hits the inventory |

## Boss ladder (attested fragments, in attested order where given)

Only the first two bosses are ever numbered. The rest is fragments — presented
in the order the streams state them, **not** as a fabricated complete ladder.

### Boss encounters named on stream

1. **Grasshopper — Level-1 boss, top of the kitchen counter.** Large grasshopper
   (`02.txt · 55:14`; "first boss… grasshopper", `01.txt · 40:40`). Reward:
   halberd-functioning long-range weapon (intended final form: a weapon made
   from the grasshopper's arm; halberd was the prototype placeholder,
   `02.txt · 55:30`, `1:28:47`).
2. **Red Wasp — "on the window", second boss.** Framed, in his cut-off phrase,
   "like the old [arena]" (`01.txt · 1:03:53`). Preceded by **two mini-boss
   wasps**, one of them a **yellow wasp** (`01.txt · 2:17:40`).
   - Related accepted idea: a **predatory house wasp that lays eggs on a
     victim** — chat suggestion he adopts on the spot: "that's happening.
     We're getting that." (`02.txt · 1:30:44`) **Tentative-locked** (adopted,
     undesigned).
3. **Sink Spider — kitchen sink.** Origin anecdote: a spider he actually had in
   his sink ("you guys remember that back in the day, I actually did have a
   sink spider", `01.txt · 05:42`). The on-stream AI concept merges a **bottle-cap
   shield and cobweb** into its Gothic arena (`01.txt · 05:57`) — that blend is
   an **AI proposal**, not his words. He reframes the living room into two parts
   and moves the spider fight into the sink (`01.txt · 1:04:15`).
   (The fancy "Drain Widow" variant proposed in the art pass was rejected as
   too fancy/Persona-like — `01.txt · 11:14`.)
4. **The Rat — fought TWICE (Locked).** "You're going to fight a rat twice in
   the story. The first time… you have to kill the rat. The second time… in the
   attic" as an add fight (`01.txt · 23:47`).
   - **First fight:** in the first rat combat you can **cut the rat's tail
     off**; if you do, "you will fight the rat's tail separately rather than
     during the fight inside the attic" (branching consequence, wording
     ambiguous — flag, don't resolve) (`02.txt · 35:40`).
   - **Second fight — the Undead/Rotting Rat (Aura of Rot boss)**, in the
     attic: the rat is **rotting and dying**, maggots crawl out of its stomach
     and must be killed as they emerge — the comparison given is the **Phalanx
     boss from Demon's Souls** (a boss that *is* its add swarm) (`01.txt · 23:57`).
     Body-horror dressing (**Locked** detail): maggots/rats crawling over the
     whole body **except the face**; a maggot crawling in and out of one eye,
     in the mouth too, through the collarbone "as if asking you to kill it"
     (`02.txt · 36:07`). Mechanics (**Locked**): proximity inflicts a **poison
     debuff that slowly saps health**; you must also **destroy the corpse**
     (`02.txt · 35:27`). Environmental hazard: while you fight, a **human
     walks around the attic trying to step on you** — scale/framing refs given
     are Shadow of the Colossus scale with the perspective of the last boss of
     Super Mario World 2: Yoshi's Island (`01.txt · 24:40`).
5. **Snake — inside the bathtub** (bathroom). Named once, no moveset:
   "There's going to be a snake inside the bathtub" (`02.txt · 1:13:08`).
6. **Cat — bedroom chase boss.** A boss built around **running away from a
   cat** in a bedroom level, with a dedicated **cat-tear death sequence**
   ("it occurs just tearing you apart… you're just nothing") (`02.txt · 1:19:00`).
   Connected to the flight/flutter unlock (see mechanics).
7. **Lizard — window sill, third-to-last boss.** Named in the optional-boss
   rundown: "the lizard is the third to last boss" (`02.txt · 35:17`).
   No further design given.
8. **The Streamer (human) — final encounter.** Scissors/knife survival fight;
   on respect, he carries you outside instead of cutting you in half. Full
   treatment in `02-opening-and-ending.md`.
9. **Pigeon — epilogue cinematic only.** No health bar, unbeatable by design,
   baby pigeons devour you in the nest. Not a killable boss (rejected
   explicitly). See ending file.
10. **Raccoon — possible.** "There could be a raccoon" (`02.txt · 35:09`);
    stream-3 fragment about a mecha-raccoon in a treehouse half-accepted
    (`03.txt · 57:55`). **Tentative**, placement unknown.

### Optional / super-hard bosses (**Tentative** list, from his written notes)

Read aloud from his notes (`02.txt · 34:36–34:54`):

- **Cannibal roach with multiple extra legs, like Godrick** (Godrick the
  Grafted-style grafted limbs) — "Cannibal roach with multiple extra legs like
  Godric."
- **Centipede** — later classed with scorpion as high-level optional,
  super-hard bosses (`02.txt · 1:20:40`). (In a different breath he is
  "considering a centipede" for trash mobs but doubts it — `01.txt · 2:16:39`;
  the optional-boss placement is the considered version.)
- **Brown recluse spider.**

Plus viewer ideas adopted in the moment:

- **Scorpion** — "A scorpion would be… let me think, I'd make them like
  optional bosses that are super hard" (`02.txt · 1:20:40`). **Tentative.**
- **Crab boss in a breaking aquarium** — viewer idea; "That's a good idea,
  honestly" (`02.txt · 37:24`). **Tentative**, undesigned.

### NPC summons

Broken/cut-up roaches you meet can be **summoned to help fight bosses**
(`01.txt · 2:36–2:42` region, `2:30:40`). They are not multiplayer — they are
in-world helpers who later reappear as corpses/warners in NG+ (see ending).

## What is NOT specified (do not backfill)

No move lists, health values, or phase structures are given for the wasp, sink
spider, snake, cat, lizard, or raccoon beyond the fragments above. The plan
records them as **named encounters with one or two locked traits each**;
anything more would be invention.
