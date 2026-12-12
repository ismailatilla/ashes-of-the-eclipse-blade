# Ashes of the Eclipse Blade

A complete, self-contained, single-file HTML5 2D action-platformer. Everything — HTML, CSS, JavaScript, a Web Audio synthesizer, and all procedural pixel art — lives in **one `.html` file** with **zero external dependencies, CDNs, or URLs**. Open it in any browser and play.

> The kingdom of **Vaelor** has fallen into perpetual twilight after the **Eclipse Shattering** corrupted its three Citadel Wardens. You are **Kael**, the last surviving Duskblade, wielding a fractured ancestral blade whose edge answers as a lash of dusklight — absorbing the essence of fallen Wardens to restore its lost techniques.

## Play

- **Desktop:** open `index.html` in any modern browser, or play online at <https://ismailatilla.github.io/ashes-of-the-eclipse-blade/>.
- **Mobile:** open the same file on your phone. Touch controls appear automatically; rotate to landscape for the largest view.

No build step, no server required — it's one file.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | `A` / `D` or `←` / `→` | ◀ ▶ buttons / analog joystick (tilt = speed) |
| Jump | `Space` / `W` / `↑` | ▲ button |
| Attack (3-hit combo) | `J` / `Z` | ⚔ button |
| Dash *(unlock after Ch.1)* | `K` / `X` | ⇉ button |
| Parry *(unlock after Ch.1)* | `H` / `Shift` | 🛡 button |
| Crescent Slash *(unlock after Ch.2)* | hold `↑` + attack, or `L` / `C` | ⌃ button |
| Pause & settings | `Esc` | ⏸ button (top-right) |
| Fullscreen | `F` | ⛶ button (top-right) |
| Mute | — | ♪ button (top-right) |

## Combat

- **3-hit combo** — every swing's lash follows your aim (joystick direction on touch); the third hit is a heavy finisher that detonates a **shockwave** *(after Ch.1)*.
- **Mana** — combo hits 2 and 3 cost mana, which regenerates over time; an empty gauge blocks the chain. Parries refund mana, so aggressive defense feeds offense.
- **Parry** — tap PARRY at the moment of impact to deflect blows and projectiles: no damage, +15 mana, and your next strike becomes a double-damage **Riposte**.
- **Dusk Shrines** are checkpoints — full heal and mana, plus a lore whisper if hint banners are enabled.

## The Chapters

1. **The Sunken Courtyard** — rain-slicked ruins, moonlight, Hollow Soldiers and Rotting Bats. Fundamentals: move, jump, 3-hit combo.
   - **Boss:** *Warden Vane, the Rusted Sentinel* (telegraphed overhead slams and lunges).
   - **Unlocks on defeat:** **Shadow Dash** (invulnerable horizontal dash that crosses wide gaps and passes through projectiles/shields), **Combo Finisher Shockwave**, and **Parry**.
2. **The Ashforge Foundry** — molten embers, iron catwalks, rising steam, Shielded Revenants and Fire Wisps. High ledges and lava chasms that demand the new dash.
   - **Boss:** *Ignis, the Forgemaster* (ground fire waves and aerial dives).
   - **Unlocks on defeat:** **Double Jump (Air Step)** & **Upward Crescent Slash** (vertical exploration and aerial juggles).
3. **The Eclipse Spire** — shattered stained glass, violet eclipse skies, floating platforms, and **Elite** enemies: violet-tinted veterans with 1.7× health, +15% speed and better drops, marked with a ★. A vertical gauntlet combining double jump + mid-air dash.
   - **Final Boss:** *Lord Malakor, Bearer of the Eclipse* — a multi-phase fight requiring every ability: dash through beams, jump shockwaves, strike airborne weak points.
   - **Ending:** epilogue screen with completion stats (time, damage taken, parries, max combo).
4. **The Hollow Crown** *(secret — unlock by collecting all 12 ash fragments)* — the post-epilogue last vigil: a 4200px obsidian-and-gold run to the Throne of the Swallowed Sun. Dash-gated gaps, double-jump staircases, two secret niches, coronfire pools, two dusk shrines.
   - **Final Boss:** *The Hollow Crown* — a three-phase royal fight whose core stays SEALED outside attack windows: corona shard spirals, throne pillars, eclipse pulls, shard rain, regal summons — and the **Crown Verdict**, a lance you can parry to stagger it for a long riposte window.
   - **Ending:** *The Last Vigil* — its own chapter record and two achievements, kept separate from the main chronicle's best-run record.

### Fairness & checkpoints
- **No soft-locks:** every gap, ledge, and hazard is calibrated to the movement you've unlocked *so far* (Chapter 1 never requires the double jump, etc.).
- **Dusk Shrines** act as checkpoints — glowing shrines before every boss room and midway through each chapter. Dying respawns you cleanly at the last shrine with full health.
- **"Technique Restored"** banners explain each new input and reveal its touch button automatically.
- **Pause anywhere:** `Esc` / ⏸ freezes the action, and the game auto-pauses when you switch tabs or lose window focus. **Settings** — sound volume, screen shake, hint banners — persist between sessions, as does your mute state.

## Technical notes

- **Single file.** No frameworks, no assets, no network calls.
- **Procedural pixel art.** Characters, bosses, tiles, and backgrounds are drawn programmatically onto offscreen `<canvas>` elements — distinct palettes and tilesets per chapter, with full animation states (idle, run, jump, double jump, dash with afterimage trail, 3-hit combo, up-slash, hurt, death). The only exception is the whip lash, which rides a tiny embedded sprite sheet generated at build time.
- **Game feel.** Hit-stop (freeze frames on heavy impacts), screen shake (toggleable), floating damage numbers, and parallax backgrounds that shift by chapter. Collision geometry is cached per level and particles are pooled with a hard cap, keeping the frame stable on mobile.
- **Web Audio.** All sound effects and chapter-specific ambient synth loops are generated procedurally via the Web Audio API and unlocked on first touch; the mixer resyncs cleanly after pause/background interruptions.
- **Mobile-first.** `touch-action: none`, no pull-to-refresh, no pinch-zoom, no text selection. Safe-area insets for notched devices, 44px+ touch targets, auto-scaling for portrait and landscape, and a full keyboard fallback.

## Story

Delivered lightly and non-intrusively: brief atmospheric title cards and 1–2 line dialogue/lore banners at chapter starts, shrine discoveries, and boss intros — all tap-to-skip so the action stays fast.

## What's new in v1.6.0

- **Secret Chapter IV — The Hollow Crown** — all 12 ash fragments unseal a fourth chapter on the title screen (the locked button shows your ◆ progress): an obsidian-and-gold gauntlet to the Throne of the Swallowed Sun with dash gaps, double-jump stairs, secret niches, coronfire pools and two shrines.
- **The Hollow Crown boss** — 210 HP (336 in NG+), three phases, SEALED core outside attack windows. Corona spirals, throne pillars, eclipse pulls with void novae, shard rain, regal summons of guards and relics — and the Crown Verdict lance, parryable into a stagger window.
- **Three new enemies** — Obsidian Guard (frontal block; heavy hits BREAK it; shield only down during recover), Relic Idol (dormant statue → void-burst volleys), Stiletto (crouch-tell dash assassin).
- **The Last Vigil ending** — the chapter-IV finale writes its own record (BEST · CHAPTER IV) and unlocks THE HOLLOW CROWN FALLS + THE LAST VIGIL achievements without touching your main-chronicle best run; New Game+ is offered right there.
- **Chapter-IV audio identity** — 55Hz ritual drone, bell falls, gold shimmer, plus four new synthesized boss cues (corona, pull, pillar, verdict).
- **Migration-safe** — pre-v1.6 records, fragments and unlocks load untouched; nothing resets.

## What's new in v1.5.0

- **Chronicle & achievements** — 17 achievements tracked across sessions (first blood, parry acolyte, unbroken chain, fragment milestones, flawless runs, NG+ cycles…), with toast notifications and a scrollable **Chronicle** panel from the pause menu that also shows your personal records: best time per chapter, best run, completions, deaths and NG+ cycles.
- **Chapter select** — the title screen now lets you jump straight into any unlocked chapter (Ch. II needs Shadow Dash, Ch. III needs Air Step; picking a chapter restores the techniques it requires).
- **New Game+** — after the epilogue, restart the campaign with enemies at 1.6× HP per cycle (and tougher hits from the third cycle on, capped). Cycle count shows in the HUD, the epilogue and your records.
- **Ash fragments & secret rooms** — 12 hidden ember fragments (4 per chapter) tucked into optional nooks: above enemy patrols, behind dash gaps, and in four secret one-way-platform rooms gated by jump / dash / double-jump. Fragments unlock lore shards (rain ledgers, pour-counts, glass weeping…) and chapter memories; all 12 unlock a codex and the ASH HOARDER achievement. Best counts persist per chapter, and fragments survive death within a chapter.
- **Story consistency** — the in-game prologue card now matches the established weapon identity ("a lash of dusklight").

## What's new in v1.4.1

- **Fairness pass** — a full code audit landed: boss-kill unlocks can no longer be lost to a player-death race, the combo counter now truly resets on timeout, the post-finisher window no longer skips the free combo hit, dash afterimages face the right way, and a vent death can no longer carry into the shrine/exit logic of the same frame.
- **Boss tuning** — Lord Malakor 200→160 HP with rescaled phase thresholds, phase-3 core window widened (1.4→1.8s) and beam fan trimmed (5→4); Vane's lunge tell lengthened (0.25→0.35s, dash reach preserved) with an audio cue; Ignis's fire-wave tell now ticks audibly.
- **Polish** — heart pickups blink, respawn clears dialogs/input/hit-stop, the epilogue can't be covered by a lingering lore dialog, iOS hides the unsupported fullscreen button, and touch-button/key-hint contrast improved.

## What's new in v1.4.0

- **Parry & Riposte** — a defensive timing technique unlocked after Chapter 1: deflect blows and projectiles, refund mana, empower your next strike.
- **Pause menu + persistent settings** — volume slider, screen-shake toggle, hint/lore toggle; auto-pause on tab switch; settings and mute survive reloads.
- **Elite enemies** — violet ★ veterans in Chapters 2–3 (more HP, faster, elite sentries fire 8-way, better drop rate).
- **Performance** — cached collision geometry, capped particle pool.
- **Mobile polish** — safe-area insets, 44px top-right buttons, joystick state reset on window blur.
- **Fixes** — Revenant health tuned (26→22); the combo-finisher shockwave no longer stacks a burst of waves on a whiffed swing; respawn now fully clears summoned enemies.

## License

Released under the **MIT License** — see [LICENSE](LICENSE). You are free to use, modify, merge, publish, distribute, sublicense, and even sell copies of this game, provided the copyright notice and this permission notice are included in all copies or substantial portions of the software.

---

Built as a single-file game demo. Feel free to fork, tweak, and reuse.