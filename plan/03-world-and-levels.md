# 03 · World & Levels

## World structure (**Locked**)

- **The whole house is the world.** His stream-3 planning breakthrough: first
  work out "what the layout or the house plan would be… then make every room
  and area into its own unique level. Then each level would need different NPC
  placement. And then there would have to be a platforming element. And then
  there need to be special roach mechanics and abilities"
  (`03.txt · 22:54`). So: **house floor-plan first, then 10 levels built from it**.
- **10 levels, each a different spot** (`01.txt · 2:54:57` era note "10
  different levels"; `03.txt · 24:49` "10 levels or something";
  `03.txt · 57:07` "10 levels and each level would have to be a different
  spot"). He also states flatly: "It's going to be a full game… 10 levels to
  it. There's going to be bosses. There's going to be different framing as
  well" (`01.txt · 1:26:36`).
- **Vertical journey:** you start at the bottom (pantry, back of the pantry in
  darkness) and work your way **up** through the house — the stairway to the
  final level is "paved with the corpses of roaches" (`01.txt · 00:51`).
- **Scale rule:** real-world sediment is at real-life scale; the roach is
  scaled to *near* real relative size ("give it the same dimensions as it
  would have in real life besides the roach itself… try to even make it kind
  of close with the size of the roach itself", `02.txt · 1:26:21`). Earlier
  prototype pass simply multiplied the pantry and its props ~5× (300–500%)
  so jars/pots "tower over you" like a cathedral (`01.txt · 1:17:48`) — same
  intent, two implementations (**Evolved**: real-life proportions anchored to
  oven/counter in stream 2).
- **Every level = platforming + its own NPC set + a roach mechanic emphasis.**
  Enemy placement should be "at convenient spaces that make it interesting",
  with a deliberate surprise element he asks the AI to add creatively
  (`02.txt · 12:47`).

## Level 1 — Pantry → Kitchen floor → Counter (the one fully designed level)

This is the only level specified in depth (stream 1's playable pantry prototype
+ stream 2's full Level-1 brief and critique). Everything below is **Locked**
unless marked otherwise.

### Route & shape

- Start: **back of the pantry** (bottom floor of the kitchen), near-total
  darkness; walk toward the door light into the brother-fight arena
  (see `02-opening-and-ending.md`).
- Exit: the pantry/cupboard is on the kitchen floor. You emerge **under closed
  cupboard doors, from darkness into a thin strip of kitchen light**
  (`02.txt · 1:00:32`, stream-2 revision of the stream-1 "one door ajar" staging).
- Explore around the **kitchen floor**, then **climb up the kitchen** —
  trash, debris, utensils — until you reach the **top of the counter**, where
  the level's boss waits (`02.txt · 12:18`, `12:44`).
- Design reference (**Locked**): a **reverse Blighttown** (Dark Souls 1) crossed
  with the downward first level of Lords of the Fallen — "reverse engineer an
  environment similar to Blighttown but from the reverse… create it in a kitchen
  setting with dark fantasy" (`02.txt · 09:37`). Blighttown's boss is Chaos
  Witch Quelaag across the poison swamp; its torches mark ladders — he tests the
  AI on this, then inverts it: a climb *up* a poison-swamp-like trash floor.
- Floor dressing: bottle caps, garbage, dead roaches ("especially dead roaches.
  Not too many, but a tasteful amount"), blood on the floor (kept — "I like
  the bottom where there's blood on the floor"), cracked and lifted tiles,
  debris everywhere (`02.txt · 08:12`, `58:04`).
- The whole room should read as a **hoarder/crack-home pile**: "make this whole
  room look like… a hoarder house, but it's a crack house, but it's not a
  crack house, it's a crack home" (`02.txt · 56:53`). The climb path is a
  **pile of books and assorted kitchen utensils** (pot, pan, spatula…) — not
  books on stilts/pedestals (**Locked correction**, `02.txt · 56:27`).
- The path up must be **non-obvious**, with **alternate routes that look
  impossible** (`02.txt · 58:28`). The too-obvious version (books as platforms +
  lit candles showing the way) was explicitly rejected: in Blighttown torches
  mean ladders, but "there are no ladders [here], so there would be no reason
  to have the lights" (`02.txt · 57:37`). **Candles removed.**
- Checkpoint philosophy: **no reset-to-checkpoint gating** — he rejects the
  prototype's checkpoint that teleports you back when you get too far from it:
  "get rid of this checkpoint thing where it resets you back… Nobody wants
  that" (`02.txt · 56:14`). (Dark-Souls-style bonfire checkpoints as *rest/save
  points* exist in the prototype's route data, but being yanked back to them
  is out. Exact checkpoint/respawn behaviour = **Open**, see mechanics file.)
- Death-by-sharp drops you back into this same body system (snipped, 20%
  health), so Level 1 must be traversable while crippled — implied, not
  explicitly tested on stream.
- Enemy roster for this area: **five types** — small ant, big ant, fly,
  rolling roly-poly, club-carrying big roly-poly (`02.txt · 15:56` update).
  Full entries in `04-enemies-and-bosses.md`.

### Level-1 boss: the Grasshopper

- **At the top of the counter** (end of Level 1), a **large/big grasshopper**
  (`02.txt · 55:14`; also named first boss in stream 1, `01.txt · 40:40`,
  `1:03:48`).
- Reward (**Locked**): killing it gives a weapon "that is going to function
  like a halberd that has a longer range than your current spear, your
  current needle" (`02.txt · 55:30`). In the prototype this was a placeholder
  halberd; the intended final form is a weapon made from the **grasshopper's
  arm** (`02.txt · 1:28:47`).

### Level-1 movement locks

- **No double jump in Level 1** (**Locked**, repeated twice): "you got to get
  rid of this double jump because we don't have time for that yet. This is
  literally the first level" (`02.txt · 54:58`, `58:40`).
- Falling uses a **landing flutter** animation only: wings come out a little
  and soften the fall ("a flutter as he lands") as *foreshadowing* of the
  later wing mechanic — "that's going to be a larger mechanic later on in the
  game, but right now it's not going to be" (`02.txt · 58:53`).
- Sprint as a held input also does not exist yet in Level 1: base speed is promoted to sprint pace, and sprint returns as a L2/L3 maturation unlock (see 05-combat-and-mechanics.md).

## Levels 2–10 — attested fragments (order is partial, not invented)

No complete level list is ever recited. What follows is every level-relevant
fragment, with its source, assembled in the fragments' own terms. Gaps are
marked rather than filled.

| Order fragment | Place / content | Source |
|---|---|---|
| After pantry | **Kitchen floor → counter top** (Level 1), grasshopper boss at top | `02.txt · 12:18`, `55:14` |
| Boss #2 (named) | **Red wasp "on the window"** — framed like an old [arena ref, cut off] | `01.txt · 1:03:53` |
| Kitchen, other part | **The sink — Sink Spider boss** ("fight the spider in the sink because remember whenever I had the spider in my sink") | `01.txt · 1:04:15` |
| Next segment | **First rat fight** (segments the living room into two parts, then reframes: kitchen-spider + first-rat) | `01.txt · 1:04:15` |
| A later level | **Bedroom** — a boss where you **run away from a cat**; includes a cat-tear death sequence; connected to learning to fly/flutter | `02.txt · 1:18:55` |
| Unplaced | **Bathroom — a snake inside the bathtub** ("There's going to be a snake inside the bathtub") | `02.txt · 1:13:08` |
| Late | **Attic — undead/rotting rat**, second rat fight (see boss file) | `01.txt · 00:47` era, `02.txt · 35:22` |
| Third-to-last | **Window sill — lizard boss** ("The lizard is the third to last boss") | `02.txt · 35:17` |
| Final approach | **Stairway to the final level paved with roach corpses** | `01.txt · 00:51` |
| Final level | **The streamer encounter** (human with scissors/knife → respect → outside) | `01.txt · 2:18:41`; `02.txt · 1:13:24` |
| Epilogue (cinematic) | **Outside** — family, hike, pigeon nest | `01.txt · 2:23:41` |

Additional unplaced/tentative spots:

- **Raccoon** — "There could be a raccoon" (`02.txt · 35:09`); a stream-3
  viewer/AI fragment mentions a "mecha raccoon boss inside the treehouse"
  (`03.txt · 57:55`) which the streamer half-accepts ("Yeah, there could be a
  raccoon"). **Tentative** — possibly an outside/treehouse encounter.
- **Aquarium crab** — viewer idea ("Have an aquarium that breaks with a crab
  boss encounter"); streamer: "That's a good idea, honestly" (`02.txt · 37:24`).
  **Tentative**, no placement.

## Places mentioned only as references (not Roach Souls levels)

- The mech/Gundam game, the Roach Raid browser arena, the dog game — separate
  projects/tests on the same streams, excluded (see `sources.md`).
