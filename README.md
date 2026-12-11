# Ashes of the Eclipse Blade

A complete, self-contained, single-file HTML5 2D action-platformer. Everything — HTML, CSS, JavaScript, a Web Audio synthesizer, and all procedural pixel art — lives in **one `.html` file** with **zero external dependencies, CDNs, or URLs**. Open it in any browser and play.

> The kingdom of **Vaelor** has fallen into perpetual twilight after the **Eclipse Shattering** corrupted its three Citadel Wardens. You are **Kael**, the last surviving Duskblade, wielding a fractured ancestral greatsword that absorbs the essence of fallen Wardens to restore its lost techniques.

## Play

- **Desktop:** open `index.html` in any modern browser, or play online at <https://ismailatilla.github.io/ashes-of-the-eclipse-blade/> (once Pages is enabled).
- **Mobile:** open the same file on your phone. Touch controls appear automatically; rotate to landscape for the largest view.

No build step, no server required — it's one file.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | `A` / `D` or `←` / `→` | ◀ ▶ buttons |
| Jump | `Space` / `W` / `↑` | ▲ button |
| Attack (3-hit combo) | `J` / `Z` | ⚔ button |
| Dash *(unlock after Ch.1)* | `K` / `X` | ⇉ button |
| Crescent Slash *(unlock after Ch.2)* | hold `↑` + attack, or `L` / `C` | ⌃ button |
| Mute | — | ♪ button (top-right) |

## The Three Chapters

1. **The Sunken Courtyard** — rain-slicked ruins, moonlight, Hollow Soldiers and Rotting Bats. Fundamentals: move, jump, 3-hit sword combo.
   - **Boss:** *Warden Vane, the Rusted Sentinel* (telegraphed overhead slams and lunges).
   - **Unlocks on defeat:** **Shadow Dash** (invulnerable horizontal dash that crosses wide gaps and passes through projectiles/shields) + **Combo Finisher Shockwave**.
2. **The Ashforge Foundry** — molten embers, iron catwalks, rising steam, Shielded Revenants and Fire Wisps. High ledges and lava chasms that demand the new dash.
   - **Boss:** *Ignis, the Forgemaster* (ground fire waves and aerial dives).
   - **Unlocks on defeat:** **Double Jump (Air Step)** & **Upward Crescent Slash** (vertical exploration and aerial juggles).
3. **The Eclipse Spire** — shattered stained glass, violet eclipse skies, floating platforms, Elite Eclipse Knights. A vertical gauntlet combining double jump + mid-air dash.
   - **Final Boss:** *Lord Malakor, Bearer of the Eclipse* — a multi-phase fight requiring every ability: dash through beams, jump shockwaves, strike airborne weak points.
   - **Ending:** epilogue screen with completion stats (time, damage taken, max combo).

### Fairness & checkpoints
- **No soft-locks:** every gap, ledge, and hazard is calibrated to the movement you've unlocked *so far* (Chapter 1 never requires the double jump, etc.).
- **Dusk Shrines** act as checkpoints — glowing shrines before every boss room and midway through each chapter. Dying respawns you cleanly at the last shrine with full health.
- **"Technique Restored"** banners explain each new input and reveal its touch button automatically.

## Technical notes

- **Single file.** No frameworks, no assets, no network calls.
- **Procedural pixel art.** Characters, bosses, tiles, and backgrounds are drawn programmatically onto offscreen `<canvas>` elements — distinct palettes and tilesets per chapter, with full animation states (idle, run, jump, double jump, dash with afterimage trail, 3-hit combo, up-slash, hurt, death).
- **Game feel.** Hit-stop (freeze frames on heavy impacts), screen shake, floating damage numbers, and parallax backgrounds that shift by chapter.
- **Web Audio.** All sound effects and chapter-specific ambient synth loops are generated procedurally via the Web Audio API and unlocked on first touch.
- **Mobile-first.** `touch-action: none`, no pull-to-refresh, no pinch-zoom, no text selection. Auto-scales for portrait and landscape. Translucent, responsive multi-touch on-screen buttons with a full keyboard fallback.

## Story

Delivered lightly and non-intrusively: brief atmospheric title cards and 1–2 line dialogue/lore banners at chapter starts, shrine discoveries, and boss intros — all tap-to-skip so the action stays fast.

## License

Released under the **MIT License** — see [LICENSE](LICENSE). You are free to use, modify, merge, publish, distribute, sublicense, and even sell copies of this game, provided the copyright notice and this permission notice are included in all copies or substantial portions of the software.

---

Built as a single-file game demo. Feel free to fork, tweak, and reuse.