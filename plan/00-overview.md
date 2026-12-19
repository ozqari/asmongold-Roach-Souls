# Roach Souls — Development Plan (exported from livestream transcripts)

> Source: `src/01.txt`, `src/02.txt`, `src/03.txt` — three livestreams in which the
> streamer talks through the Roach Souls plan while also playing/testing other
> things. This folder extracts **only the Roach Souls material**. Everything else
> (other test games, chat, off-topic segments) is listed under "Excluded" in
> `sources.md` so the cut can be audited.
>
> Timestamps like `01.txt · 38:52` point at the exact moment in the transcript.
> Status tags used throughout:
> - **Locked** — stated as a decision ("this is how it's going to be")
> - **Planned** — intended, not finally designed
> - **Tentative** — idea floated / viewer suggestion he liked but didn't lock
> - **AI proposal** — suggested by the AI assistant on stream, *not* decided by the streamer
> - **Evolved** — changed between streams; the later version supersedes the earlier-notes version
> - **Open** — explicitly undecided or never specified in the transcripts

## The game in one paragraph

Roach Souls is a 3D Dark Souls-style action game played as a cockroach (**Locked** —
`01.txt · 02:12`). You are a young roach who has lived its whole life in a pantry,
hiding there with your mother and three brothers because your father was killed
outside. You decide to leave, fight your way past your brothers — who try to stop
you — and climb out of the pantry, across the kitchen, and through the rooms of a
house, fighting its insects and animals level by level (10 levels, **Locked**).
As you travel you physically **age**: you grow larger and darker, your carapace
hardens (unlocking blocking halfway through), and your wings mature (unlocking
flutter/double-jump later). The final encounter is the streamer himself — a human
with scissors or a knife — whom you must survive long enough to earn his respect;
instead of cutting you in half, he puts you outside. The epilogue turns dark: free
outside, you start a family, and one day a pigeon takes you to its nest, where the
baby pigeons tear you apart and eat you alive — and your son fleeing back into the
house becomes the "older brother" of the next playthrough (**New Game+ cycle**).

## Core pillars (as stated on stream)

1. **The vision first, one step at a time.** Concept art is locked *before* 3D
   modelling because the art frame is the foundation every later asset is built
   from (`01.txt · 28:11–28:52`, `44:56–45:37`). He repeatedly returns to this:
   "the beginning is what matters the most because that's what everybody's going
   to see" (`01.txt · 2:32:22`).
2. **Dark, depressing, dreadful — but readable.** A "dank" Blighttown-like kitchen:
   dark fantasy, grimy, threatening, deep shadows, small warm amber lights
   (`02.txt · 17:32–17:41`; **Locked** art direction). Darkness is a mood goal,
   not an excuse for unreadable landings — checkpoints/landings must stay clear.
3. **Scale horror.** Ordinary house objects are cathedral-sized to a roach; jars
   and pots tower over you (`01.txt · 1:17:48–1:18:07`). The counter is roughly
   **two dozen roach-lengths** above the pantry floor (`02.txt · 1:07:21`).
4. **Amoral nature, not good vs evil.** "They're animals and they just rip and
   tear each other apart because it's in their nature… there's nothing evil or
   bad about them at all" (`02.txt · 1:16:30`). No human morality is applied to
   roaches ("distorted morality", `02.txt · 1:20:03`); there is no moral of the
   story — "the moral is a roach" (`02.txt · 1:16:10`).
5. **Aging is the progression system.** Movement, colour, size, carapace and wings
   all change as the roach matures through the 10 levels (details in
   `05-combat-and-mechanics.md`).
6. **Good over easy/hard.** "I don't want the game to be easy or hard. I want it
   to be good." (`01.txt · 1:06:42`) Explicitly **no stamina bar** — insect energy
   expenditure doesn't work like a mammal's, and "who actually likes stamina?"
   (`01.txt · 1:04:57–1:05:43`; **Locked**).

## At a glance

| Item | Plan |
|---|---|
| Genre / perspective | 3D third-person Dark Souls-style action (**Locked**; exact camera framing still being tuned) |
| Engine / tools | Unreal Engine 5 + Blender (5.3 installed), Blueprints for the prototype (`01.txt · 51:10`) |
| Structure | 10 levels, one per spot/room of a house (`01.txt · 1:26:38`; `03.txt · 57:07`) |
| Form | Full game, not a demo (`01.txt · 1:26:24`); free browser release intended (`03.txt · 43:01`) |
| Player | A young pantry roach; fights its 3 brothers in the tutorial/opening |
| Signature mechanic | Death by a sharp attack **snips you in half**: continue at 20% health with a severe speed penalty until you repair it (`01.txt · 00:58`) |
| Defensive progression | Parry from the start → **Block unlocks halfway** when your own carapace hardens (`01.txt · 38:54`) |
| Final encounter | The streamer (human, scissors/knife): survive → earn respect → carried outside |
| Ending | Pigeon epilogue cinematic → death → New Game+ cycle |

## How this export is organised

| File | Contents |
|---|---|
| `01-story-and-dialogue.md` | Backstory, family, the three brothers, the mother, death-by-snipping, themes, and every proposed line of dialogue |
| `02-opening-and-ending.md` | The opening sequence (and the undecided anime-intro question), the final streamer encounter, the pigeon epilogue, and the New Game+ cycle |
| `03-world-and-levels.md` | House-as-world structure, Level 1 in depth (pantry→kitchen climb), and the attested level/boss-order fragments for the remaining levels |
| `04-enemies-and-bosses.md` | Level-1 enemy roster, every named boss and mini-boss, optional bosses, and design rules ("every NPC has its own damage type") |
| `05-combat-and-mechanics.md` | Weapons, moves (punch/swing/lunge/parry/block/roll/flutter), aging unlocks, summons, checkpoint philosophy, controls notes |
| `06-art-audio-and-ui.md` | Art direction & colour numbers, the pantry-door lighting setup, character model spec (6 legs, shield, needle, wings, scarf saga), UI ideas, music direction |
| `07-production-plan-and-open-questions.md` | Build pipeline (Blender→Unreal), prototype status during the streams, debug-panel plan, release intent, and the full list of open questions/contradictions |
| `sources.md` | Transcript provenance, timestamp index of key moments, and the excluded (non–Roach Souls) content |
| `roach-souls-full-plan.md` | All of the above concatenated into one downloadable document |

## Reading notes / honesty flags

- The streamer thinks out loud and corrects himself constantly (he calls it his
  own "mental latency / verbal dyslexia" — `01.txt · 2:46:26`). Where a later
  stream refines an earlier note, this export keeps **both** and marks the later
  one **Evolved** rather than silently merging them.
- Lines spoken by the AI assistant on stream and by chat are **not** treated as
  the streamer's decisions. They are labelled **AI proposal** / **Tentative**
  (viewer idea he reacted positively to) where they appear at all.
- Some specifics are stated once and never again (e.g. the exact
  "−80% speed" penalty). Those are kept with their single timestamp so they can
  be re-checked instead of being laundered into false certainty.
- Nothing in this folder invents content the transcripts don't contain. Gaps are
  collected in `07-production-plan-and-open-questions.md`.
