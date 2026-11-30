# Cyber Draft Duel 2D: project history

Written 2026-11-30. It covers the project from the first prototype (2026-08-23) to the decision to start over (2026-11-02).

Sources: the git history of `master` and `claude/project-thread-mzmcch`, `HANDOFF.md` and the `docs/` folder on that branch, the project's Claude threads, and the "Ideas worth keeping" summary. A lot of the work happened in the local folder `D:\vapecoder\cyber-draft-duel-2d`. The newest code (2026-10-14) is only on the `claude/project-thread-mzmcch` branch, not on `master`. The APK builds were never committed.

## In short

Cyber Draft Duel 2D is a portrait Android auto-battler made in Godot 4.7.1 with GDScript. You draft 4 of N unit types, build a squad with "pick 1 of 3" cards, and watch a deterministic battle. Between rounds you grow the squad.

The game loop, the simulation and the tests worked well from early on. Most of the time and trouble went into art. The project tried Meshy, ChatGPT, Codex and local Stable Diffusion, and spent a long time slicing and lining up sheets. Then on 2026-10-14 all art moved to vector sprites drawn in Python. On 2026-11-02 Ernest decided to rebuild from scratch. Claude will build it alone, with all art drawn in code.

## Timeline

| Date | What happened |
|---|---|
| 2026-08-23 | First proof of concept: one vertical lane in portrait, a chibi 2D sprite, animation in code only. |
| 2026-08-27 | First balance harness. The spread in win rates fell from 37.8 to 10.6 points. |
| 2026-09-08 | Full 2D rebuild: 5 units, ranked and casual modes, formations. |
| 2026-09-09 | Fixed a Medic vs Medic stalemate where matches ran to 90 s. |
| 2026-09-10 | Visual redesign in a soft-shaded painted style. New HUD, splash screen, icon navigation, Unit Detail screen, painted panels and arena floors. |
| 2026-09-11 | Demolitionist Firestorm, squad deployment using the growth cards, real Lv2/Lv3 idle art for all 5 units. Debug APK at 74.5 MB. |
| 2026-09-25 | Project README. This is still the head of `master`. |
| 2026-10-03 to 10-04 | Five new units (Bulwark, Phaseblade, Cryotek, ArcRelay, Nullbreaker), generic abilities in the sim, Aegis shield effect, regression suites, and many generated art sheets. `HANDOFF.md` written. |
| 2026-10-07 | Work moved from the repo to Ernest's local folder. Tier upgrade prompts written, a QA thread set up, sizes and foot lines fixed, all 10 units made playable, first 10-unit APK. |
| 2026-10-08 | Build `20261008b`: Lv3 = 4x base stats, a cap of 40 units per side, Medic heal set to 34. Field Medic is flagged as a near must-pick. |
| 2026-10-14 | Stand-ins for missing art, then the move to Python vector art for all 10 units. Three QA rounds, ending with build `20261014c` at 64 MB. QA runs are muted from now on. |
| 2026-11-02 | Ernest decides to start over. "Ideas worth keeping" is written as the brief. |
| 2026-11-30 | This history file. |

## Phase 1: prototype and 5-unit game (August to September 2026)

The first commit was a small proof of concept: one portrait lane, one chibi sprite, and motion done in code. On 2026-09-08 it was rebuilt as a full 2D game with 5 units: Enforcer, Trooper, Marksman, Demolitionist and Field Medic. It also got ranked and casual modes.

Most of the core rules were settled here and are still worth keeping:

- **Draft** 4 *different* unit types. The bot follows the same rule.
- **Deploy** with the same 1-of-3 growth cards used between rounds. A separate deploy screen was built, and Ernest rejected it in favour of the cards.
- **Battle** in a seeded simulation with a fixed step of 1/60 s. The same seed and squads always give the same fight. The sim never touches rendering.
- **Grow** after each decisive round: add a Lv1 unit, double a stack, or level a stack up. Double offers show only 55% of the time, because doubling was too strong.
- **3 lives per side**, at most 10 rounds, and a draw replays with a new seed.
- **Meta layer:** Bits currency, tier unlocks per unit, a rating ladder, and three arenas (Asteroid Belt, Frozen Reach, Molten Core). None of these numbers were ever playtested.

On 2026-09-10 and 09-11 the look changed to a soft-shaded painted style, inspired by Draft Showdown. That meant generated art for units, icons, panels and floors. The Lv2/Lv3 idle frames were redone in the new style. The attack, walk and retreat frames for those levels stayed in the old flat style, and that gap became the main art problem.

## Phase 2: 10 units and the art pipeline (October 3 to 7)

A Codex session on Ernest's PC added five more units with their own roles: Bulwark (shield guardian), Phaseblade (fast melee), Cryotek (slowing splash), ArcRelay (chain lightning) and Nullbreaker (anti-shield sniper). Every Lv2 and Lv3 ability is data on the unit's definition plus one generic check in the sim. The sim never branches on a unit's name.

The art came from a mix of tools. Each had its own problems:

- **Meshy:** best single frames, but its moderation blocked multi-panel prompts.
- **ChatGPT:** most consistent sheets, but Ernest had to relay every file by hand.
- **Codex on Ernest's PC:** made most of the October sheets, and was limited by usage caps.
- **Local ComfyUI with a custom LoRA:** free, but weapons drifted between frames.

On 2026-10-07 Ernest set up the work with Claude:

- A repo watcher was set up and then removed the same day. All changes from then on came from Claude sessions working in the local folder.
- A Claude session picked up the Codex work and pushed it to `claude/project-thread-mzmcch`. It found 136 PNGs that were never imported and fixed that. At that point 95 of 120 animation sets had art.
- A separate thread wrote upgrade prompts for Lv1 to Lv3 (`art_prompts/2026-10-07_tier_upgrades/`). It found that tiers looked the same because each tier was made as an edit of the one below. It also found that the Lv2 cyan and Lv3 orange glows clashed with the cyan and orange team rim colours.
- A high-effort QA thread reviewed every milestone from then on.

Fixes on 2026-10-07 came out of that QA:

- Units shrank when attacking, because the slicer fit each sheet on its own. Demolitionist Lv2 was 487 px tall idle and 321 px attacking. Each sheet is now scaled to the unit's idle size.
- Feet jumped when units started moving. Action frames now sit on the idle foot line.
- Crouched poses came out too big. 18 sets were corrected by measuring helmet width.

## Phase 3: balance and the 10-unit APK (October 7 and 8)

Ernest asked for all 10 units working, balance and mechanics tested, and an APK for his phone. The first 10-unit build (`20261007`, 105 MB) had all abilities working. It changed these numbers:

- Medic heal: 38 to 30.
- ArcRelay damage: 15 to 17.
- Levelling up raised to the same power as doubling. A player who levelled first went from 5 to 32 wins out of 48 test matches.

QA re-ran the harness (2,238 battles, identical results) and found three problems:

- A squad became much weaker.
- Going from Lv2 to Lv3 was still a weak pick.
- Doubling let squads grow to more than 100 units.

Build `20261008b` fixed these:

- **Level power doubles per level:** Lv2 = 2x and Lv3 = 4x base stats.
- **A hard cap of 40 units per side on the field.** Extra units add strength to the units shown. QA found it could still leak to about 51, and a later commit made the cap strict.
- **HP bars show only on damaged units** in big fights.
- **Medic heal set to 34.** At 30, one Medic squad dropped to 19%.

**Open decision: Field Medic.** It became the default fourth pick. Every winning test squad had one, and the one squad without a Medic won about 15%. The options offered were diminishing repeat heals (recommended), a second source of healing, or accepting it. This was never decided. It is carried into the fresh start as an open question.

## Phase 4: the move to vector art (October 14)

25 animation sets still had no art. The session first made stand-ins from each unit's own art and wrote prompts for the missing sheets. Ernest rejected the stand-ins. He also asked again that Lv2 and Lv3 be creative new designs, not colour changes.

Codex started on the missing sheets. Next to it, a Python prototype drew Cryotek from shapes on a skeleton. Ernest chose vector art because it has no generator artifacts. He approved it after an Enforcer test at all three levels, on one condition: the animation had to be more interesting than simple bobbing.

What the vector system does:

- Each character is a set of parts on bones: faceted armour plates, gradients, bevels, highlights and glowing parts with bloom.
- It is drawn at 4x size and scaled down, into 512 px frames that face screen-right.
- Each animation has 8 frames: idle, walk, attack and retreat, with wind-up, follow-through and settle.
- Each unit has its own attack (rifle burst, sniper charge, grenade lob, heal pulse, shield ram, blade dash, cryo spray, chain lightning, rail shot).

QA took three rounds:

1. **First vector build (58 MB).** For six units, Lv2 changed only 1 to 3% of the outline. All units shared one walk and one body size, and ranged attacks were a still pose plus a flash.
2. **After fixes.** Lv2 is 7% bigger and Lv3 14% bigger, each with new gear. Units got their own body sizes and walks, and ranged attacks brace, recoil and slide. The painted art was taken out of the game folder. QA found the Lv2 change was still mostly size, and Bulwark's hammer was not visible.
3. **Build `20261014c` (64 MB).** With size growth taken out, Lv2 changes the outline by 10 to 44% and Lv3 by 22 to 41%. Bulwark's hammer shows in every frame. The new walks can be told apart side by side. One small issue was left: Demolitionist and Medic change little from Lv2 to Lv3.

From then on, all game and test runs on Ernest's PC are muted (`--audio-driver Dummy`).

## Phase 5: fresh start (November 2)

Ernest decided to rebuild the game from scratch. Claude builds it alone, with no image generators, and keeps the "DNA of Draft Showdown" in both look and mechanics. The summary of what to keep is the doc [Ideas worth keeping for the fresh start](https://claude.ai/artifact/BAjAgkp3oUZLEuZmQw4vyw). In short:

- **Keep:** the draft, deploy, battle and grow loop; the 10 units and their roles; abilities as data; a sim with no rendering code; levels that double power; the 40-unit cap; Python vector art with truly different tiers; and the QA checks as automatic tests.
- **Drop:** every image generator and the sheet pipeline, painted art and mixed styles, generated icons and panels, the fake ad stub, and debug shortcuts.
- **Suggested build order:** sim and rules with tests, then one unit fully drawn at three levels for sign-off, then the other nine, then the match screen, then the meta layer, then Android.

Open decisions:

- One lane with nearest-enemy targeting, or rows facing rows?
- All 10 units at launch, or fewer?
- Diminishing repeat heals as the Field Medic fix?

## Lessons that cost the most time

- **Generated art used more time than everything else.** Consistency between frames, weapons that drift, moderation blocks, usage caps and hand-relayed files all slowed it down.
- **Tiers must be different designs.** Making a tier as an edit of the tier below gives a colour swap. Check by shrinking all three to about 96 px in grey. You should still be able to tell them apart.
- **Tier glows must not use the team colours.**
- **Size and foot line must stay the same across animations.** Animation amplitudes must be fractions of the sprite's scale. This bug hit four times.
- **Every buff made a different unit the new outlier.** Change one or two units at a time and re-run the harness.
- **Extra seeds barely matter in a deterministic sim.** Vary deployment and formation to get real samples. Never use exact mirror matches, because they draw forever.
- **Say what was checked and how.** Unverified claims cost the most trust.

## Where things are

| What | Where |
|---|---|
| 5-unit painted version (September) | `master`, commit `5169fb9` |
| Latest 10-unit vector version (2026-10-14) | branch `claude/project-thread-mzmcch` |
| Handoff notes (2026-10-03) | `HANDOFF.md` on that branch |
| Roster, tier designs, balance reports | `docs/` on that branch |
| Tier upgrade prompts and palette previews | project files, `art_prompts/2026-10-07_tier_upgrades/` |
| APK builds | `D:\vapecoder\builds\` (not in git) |
| Fresh start brief | [Ideas worth keeping](https://claude.ai/artifact/BAjAgkp3oUZLEuZmQw4vyw) |
