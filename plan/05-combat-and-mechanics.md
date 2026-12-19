# 05 · Combat & Mechanics

## Movement (prototype → intended)

Stream-1 offline prototype controls: **WASD** move, **Shift** run/sprint,
arrows/mouse camera, **R** reset (`01.txt · 1:15:24`). These are prototype
bindings, not a locked final scheme.

Intended movement rules (**Locked** unless noted):

- **No stamina bar.** Explicit, reasoned rejection — insects expend energy
  unlike mammals with circulatory systems, so a stamina bar "would not even
  logically make sense"; also "nobody likes stamina… just keep swinging"
  (`01.txt · 1:04:57–1:05:43`). Difficulty comes from design, not a stamina
  tax: "I don't want the game to be easy or hard. I want it to be good."
- **Base speed = sprint speed.** To stop the walk feeling sluggish he promotes
  the sprint pace to the default and removes the hold-to-sprint input early
  on (`01.txt · 1:25:58–2:09` region, confirmed `1:39:30`).
- **Sprint unlocks at Level 2 or 3** "as the roach matures"
  (`01.txt · 1:26:11`) — i.e. sprint returns later as a growth reward.
- **Jump is direct and near-vertical** in intent: stream 2 endorses a jump
  "far more straight" with fast dodging (`02.txt · 1:03:24`, agreeing with a
  viewer — **Tentative** tuning).
- **Roll exists but is secondary:** "You will be able to roll, yes, but it's
  going to be mainly a parry. It's mainly parrying." (`01.txt · 1:19:58`)
- **Walking is four-legged in animation:** the prototype splits the rig so
  **four legs walk** while the two forelimbs carry weapons/shield
  (`01.txt · 52:47`). The model itself must still read as a roach with **six
  limbs** — he corrects the AI repeatedly on this ("roaches have six legs…
  make sure he has four [sic]" and the assistant confirms "all six limbs are
  clear", `01.txt · 43:12–45:50`).
- **Landing flutter (animation now, mechanic later):** on descent the wings
  come out slightly and flutter to soften the fall (`02.txt · 58:53`).
- **Full flutter / double jump unlocks after ~Level 3–4** (`03.txt · 24:38`:
  "you'll unlock your wings, your flutter… that's going to be an unlock after
  like the third or the fourth level"). The double jump **is** the wing-flap:
  "The double jump is he flaps his wings" (`01.txt · 30:06`). Roaches "fly
  like chickens" — short, weak bursts (`03.txt · 25:13`).
  - Stream 2 contains one garbled counter-line — "make it learn how to fly.
    So, you get that at the beginning because there's going to be another
    level where you go into a bedroom and you have to [flee a cat]"
    (`02.txt · 1:18:55`). Read against the twice-stated "no double jump in
    Level 1" and the Level 3–4 unlock, treat the bedroom/cat level as the
    *reason the unlock exists*, not as a Level-1 ability. **Evolved**: locked
    unlock window = L3/L4.
- **Camera:** positioned behind/above the roach (third-person template camera
  in the prototype); stream 2 adds a hard rule — **looking up must stay up**:
  the camera never flips back over the roach when you try to look up, it stops
  at the roach's limit (`02.txt · 1:01:51`). Default camera distance later
  pulled back ~20% for more pantry in frame (`01.txt · 1:34:12`); mouse-wheel
  zoom is a later addition, default distance preserved (`01.txt · 1:36:29`).
  The exact final framing (top-down vs over-shoulder) is still being weighed
  (`03.txt · 26:53`) — the working build is third-person.

## Offence

Moves stated across streams, merged without inventing values:

- **Unarmed punch** — alternating **left/right punches** when empty-handed
  (added at chat suggestion, adopted; `01.txt · 2:44:39`).
- **Weapon swing** — a forward swing "like with a club" is the base attack
  animation in the prototype (stream 2's combat brief, `02.txt · 18:35`);
  with the needle restored as the held weapon, swings become needle strikes.
  A stream-2 build mix-up (roach holding a "little club" instead of the needle)
  is corrected back to **needle in the right hand** (`02.txt · 44:33`).
- **Lunge** — a forward lunge with the needle as a spear, "like the movie
  [300]… Leonidas… they had the spears" (`02.txt · 18:55`). Timing/window
  tuning and wall-clipping guards were delegated tasks in the prototype
  (`02.txt · 19:23`).
- **Fire magic (cigarette brother)** — fire damage introduced by the burning
  cigarette; stream 2's restatement specifies a **charged fireball at range**
  as the player-usable form (`01.txt · 37:31`; `02.txt · 1:12:05`).
- **Grasshopper halberd** — long-range weapon replacing/extending the needle's
  reach after the Level-1 boss (`02.txt · 55:30`).
- **Weapon-not-yet-held staging:** at spawn the player holds **nothing** — no
  needle, no shield — until the brother fights earn them
  (`01.txt · 2:09:37`). Inventory/ weapon-swap screen is explicitly deferred,
  not designed yet ("that's going to be an inventory screen, but I'm not even
  going to think about that today", `01.txt · 1:59:33`).

Weapons and their story sources (inventory spine):

| Weapon | Source | Type |
|---|---|---|
| Mandible (first brother's) | Pulled from Brother 1's corpse | First **two-handed** weapon |
| Fire (cigarette) | Brother 2's burning cigarette butt | Fire damage; charged fireball at range |
| Needle | The father's weapon, handed over by the mother | Generational heirloom spear/sword |
| Halberd-type (grasshopper arm) | Level-1 boss reward | Long-range polearm |
| Carapace fragment (shield) | Oldest brother's shell, broken off by the mother | Parry shield → block shield (see below) |

Tentative weapon idea (not locked): a **mantis** as a larger battle-axe-like
weapon ("That would be a good idea… maybe I might do that", `01.txt · 1:14:29`).

## Defence: parry first, block at mid-game (**Locked** progression)

1. **Parry — available from the beginning** (`01.txt · 01:12`). Style target:
   "kind of like a Dark Souls one parry but not exactly" (`02.txt · 18:44`).
   In prototype testing the parry window was found **too tight/hard**
   ("this parry is too hard", `02.txt · 51:42`) and widened a notch
   (`02.txt · 22:55`) — balance is an open tuning item, not a locked number.
2. **Block — unlocks halfway through the game.** Mechanic is diegetic: you can
   only *parry* with a *piece* of someone else's carapace; as you age, your own
   carapace hardens until you can withstand blows yourself — "halfway through
   the game will unlock the ability to block because… your carapace is hardened
   enough" (`01.txt · 38:58`; restated `02.txt · 1:18:30`).
   - Early-note variant said block comes "at the end" (`01.txt · 01:12`);
     the twice-restated **halfway** version supersedes it (**Evolved**).
3. **Shield side:** carapace shield held in the **left** foreleg, **needle in
   the right**, needle tip forward toward the light/enemy in the key art
   (`01.txt · 29:29`, `32:26`).

## Death & respawn: snipped in half (**Locked** concept, numbers partial)

- **Trigger:** dying to a **sharp attack** (a cutting/bladed hit) — not every
  death. The roach is **snipped in half** and **continues at 20% health**
  (`01.txt · 00:58`; restated `03.txt · 24:04`).
- **Penalty number (single-source):** stream 1's opening notes pair the 20%
  health with a **"minus 80% speed reduction"** (`01.txt · 01:05` — he corrects
  himself mid-sentence from "damage reduction" to "speed reduction"). Keep as
  stated-once; stream 3 doesn't repeat the figure.
- **Getting your bottom back:** "If you kill the boss, you get your bottom
  back" (`01.txt · 01:08`). Stream 3 begins a second repair condition — "if
  you do a certain amount of damage…" — and is interrupted
  (`03.txt · 24:21`). So: boss-kill repair is stated; damage-based repair is
  started-but-unfinished (**Open**).
- **Respawn fantasy:** "you respawn, but half of the body is dead"
  (`03.txt · 24:04`) — you keep playing as a halved roach rather than fully
  resetting, which is also why *encountered* roaches (NPCs and summons) are so
  often broken or cut in half.
- **Checkpoint interaction:** the prototype route uses checkpoints that let you
  drop down without resetting (`02.txt · 1:20:13`, AI build report), but the
  teleport-back-to-checkpoint behaviour is rejected (`02.txt · 56:14`). Final
  checkpoint/respawn contract is **Open**.

## Aging system (the meta-progression)

Stated repeatedly and consistently (**Locked**):

- "The narrative of the game is that the roach ages as the game goes through"
  (`01.txt · 30:16`).
- **Colour/size:** hatchlings are bright; with age a roach grows **larger and
  darker** (`01.txt · 2:45:26`). The oldest brother's near-black, +50% model is
  the reference endpoint.
- **Carapace hardening** → block unlock at halfway (above).
- **Wings mature** → flutter/double-jump unlock at L3/L4 (above); elder roaches
  have larger wings ("Roaches have larger wings than that, trust me",
  `01.txt · 30:53`).
- **Sprint** unlocks L2/L3 as maturation (above).
- Viewer-encouraged heal item (**Open**): on stream he reacts "Used the Estus
  Flask. I don't know how" (`02.txt · 1:23:51`) — no healing item is ever
  designed; listed here only so it isn't mistaken for a locked system.
- **Collectibles:** asked directly, he answers "Maybe, yeah" and moves on
  (`01.txt · 2:47:54`) — **Tentative**, undesigned.

## Summons

Cut-up roaches found in the world can be **summoned to help against bosses**
(`01.txt · 2:30:35`). No summon currency, limits, or roster are specified
(**Open** beyond the concept). NG+ recontextualises them (see ending file).

## Feedback & readability (planned, from stream directives)

- **Damage numbers/text** — he agrees to add them ("Add damage text. Yeah, I
  will do that", `02.txt · 1:28:25`) — **Tentative→Planned**.
- **Particle VFX** on hits — called out as needed ("Needs particle VFX. Yeah,
  you're right. It needs a lot of things", `02.txt · 1:24:54`).
- **Boss speed:** the grasshopper prototype "should be a little bit faster"
  (`02.txt · 1:25:04`) — tuning note, not a spec.
- **Debug panel:** an in-game real-time panel with sliders (move speed, camera
  distance, light rays, dust) so he can tune without re-prompting agents —
  he adopts the idea explicitly and repeatedly ("I'm going to make a debug
  panel… make the adjustments in game in real time", `02.txt · 1:29:40`;
  `01.txt · 2:07:35`). This is a **production tool**, listed in the production
  file; it is not a player-facing cheat menu.
