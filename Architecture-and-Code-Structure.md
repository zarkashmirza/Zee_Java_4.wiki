# Architecture and Code Structure

## Design Philosophy

To guarantee instant execution whether opened directly via `file://` from a downloaded ZIP archive or hosted statically on **GitHub Pages**, `Zee_Java_4` avoids ES module CORS restrictions and external build tools. Instead, scripts load in deterministic dependency order in `index.html` and register onto a single shared namespace (`window.MinistryBattle`):

1. `js/models.js` — Domain classes, inheritance hierarchies, and factory builders
2. `js/sprites.js` — Procedural SVG rendering and animation helpers
3. `js/audio.js` — Web Audio API music sequencer and procedural SFX
4. `js/combat.js` — Turn-based battle engine and *Protego* reaction controller
5. `js/app.js` — DOM state controller, live loadout preview, modals, and keyboard/mouse bindings

---

## Java-to-JavaScript OOP Mapping

The browser game preserves the exact object-oriented design patterns established in the Assignment #3 Java codebase (`duelist`, `wand`, `cloak`, `spell`, and `utility` packages):

| Original Java Concept | JavaScript Implementation (`js/models.js`) | Responsibility |
| :--- | :--- | :--- |
| `Duelist` (Abstract Base Class) | `class Duelist` | Encapsulates `health`, `magic`, `spellPower`, `reflexes`, potion inventory, `canCast()`, `spendMagic()`, `takeDamage()`, and recovery methods. |
| `OrderMember`, `Auror`, `DeathEater` | `extends Duelist` | Subclasses configuring faction-specific HP/MP pools, Spell Power, Reflexes, potion belt ratios, and faction spellbooks. |
| `Wand` (Polymorphic Core Base) | `class Wand` | Executes `cast(caster, defender, spell)` roll resolution and delegates core-specific passive bonuses to `evaluatePerk()`. |
| `PhoenixCoreWand`, `DragonHeartstringWand`, `ThestralCoreWand` | `extends Wand` | Overrides `evaluatePerk(caster, roll)` to implement *Last Stand*, *Overpower*, and *Death's Touch*. |
| `Cloak` (Base Armor Class) | `class Cloak` | Tracks `maxProtection`, `baseProtection`, `reflexPenalty`, `wearRate`, `absorbWear()`, and `restorePercent()`. |
| `TravelCloak`, `AurorShield`, `DarkAuraWard` | `extends Cloak` | Subclasses defining protection capacity, mobility penalty, and durability degradation rates. |
| `Spell` & `SpellbookFactory` | `class Spell`, `CastResult`, `SpellbookFactory` | Immutable spell definitions (`baseDamage`, `magicCost`, `accuracyMod`, `volatility`) and static factory constructors for duelists, rivals, and Gauntlet stages. |

---

## Module-by-Module Breakdown

### `index.html`
- **Persistent Top Utility Bar (`.topbar`):** Houses the clickable **Home** crest button (which triggers a progress-loss confirmation modal if clicked mid-duel), the live musical score indicator (`#ost-track-label`), the **Parry Window** toggle (`Normal 0.65s` vs. `Relaxed 0.95s`), and the green/red **Sound ON/OFF** toggle.
- **4 Screen Containers:** `#screen-overview`, `#screen-cutscene`, `#screen-setup`, and `#screen-arena`.
- **Inline `<svg id="arena-svg">`:** Defines reusable gradients/filters (`#ceilingPeacock`, `#emeraldWall`, `#marbleFloor`, `#sunShaft`, `#goldStatue`, `#flooEmerald`, `#spellGlow`) and dynamic mount points (`#player-sprite-root`, `#enemy-sprite-root`, `#projectile-layer`, `#protego-shield-layer`).

### `css/` Stylesheets
- **`css/app.css`:** Defines CSS custom properties (`--bg-deep: #0b0f17`, `--gold: #d4af37`, `--state-on-bg: #15803d`, `--state-off-bg: #b91c1c`), responsive grid layouts for the Setup screen, the Live Duelist Preview card, and modal dialogs.
- **`css/cutscene.css`:** Styles the Home overview card, 2×2 feature grid, control keycap strip, pulsing gold CTA button (`@keyframes goldPulse`), and 4-chapter cutscene frame.
- **`css/arena.css`:** Styles the `1000 / 370` aspect-ratio 2D Atrium stage, screen-shake animation (`@keyframes arenaShake`), floating damage callouts (`@keyframes floatUpFade`), the circular SVG *Protego* countdown ring, and the 3-column tactical command deck.

### `js/combat.js` (`MB.CombatEngine`)
- Manages the finite match state (`PLAYER_TURN` → `ANIMATING` → `ENEMY_TURN` → `ENDED`).
- Drives `requestAnimationFrame` projectile interpolation (`animateProjectile()`) and synchronizes the real-time *Protego* sweet-spot window (`triggerProtegoReaction()`).
- Tracks end-of-match telemetry (`turns`, `spellsCast`, `spellsHit`, `damageDealt`, `perfectParries`, `perksTriggered`).

### `js/app.js` (`MB.App`)
- Coordinates screen navigation and automatic soundtrack switching (`main` theme on menus; `order`, `auror`, or `deatheater` theme during live arena combat).
- Binds real-time input listeners on `#input-player-name` so typing updates the SVG avatar card and loadout summary footer on every keystroke.
- Renders the interactive 4-slot Spellbook Wheel, dynamic HUD bars, chronological Duel Chronicle log, Gauntlet rest modal, and post-match analytics modal.