# Battle for the Ministry — Wiki

**Battle for the Ministry** (`Zee_Java_4`) is the web-based evolution of the Assignment #3 Java console dueling simulator (`MinistryBattle`). It translates the original object-oriented Java domain model—factions, wands, protective cloaks, spellbooks, and turn-based combat math—into an interactive 2D wizarding RPG powered entirely by vanilla **HTML5, CSS3, SVG, Web Audio API, and ES6+ JavaScript**.

---

## Wiki Navigation

- **[[Architecture and Code Structure]]** — How the 5 JavaScript modules, 3 CSS stylesheets, and `index.html` map back to the original Java OOP packages.
- **[[Gameplay and Combat Mechanics]]** — Deep dive into the turn-based state machine, accuracy/evasion/volatility formulas, cloak durability wear, and the real-time *Protego* parry window.
- **[[Factions, Gear, and Spellbooks]]** — Complete numerical reference for all 3 factions, 12 spells, 3 wand cores, 3 protective cloaks, and 6 named rivals.
- **[[Audio and Visual Pipeline]]** — Technical breakdown of the procedural SVG Ministry Atrium, faction character rigs, and 4-track Web Audio API synthesizer.

---

## High-Level System Flow

The application runs as a self-contained Single-Page Application (SPA) driven by CSS `.screen.active` transitions and an ordered script pipeline attached to `window.MinistryBattle`:

```text
[1. Home / Overview (#screen-overview)]
         │  Click "PLAY — Enter the Ministry" (Unlocks AudioContext)
         ▼
[2. Narrative Prologue (#screen-cutscene)]
         │  4 Typewriter Chapters (or Skip via Esc)
         ▼
[3. Duelist Loadout & Live Preview (#screen-setup)]
         │  Select Name, Mode (1v1 / Gauntlet), Faction, Wand Core & Cloak
         ▼
[4. Live 2D Atrium Arena (#screen-arena)]
         ├── PLAYER_TURN  ──► Cast Spell / Health Draught / Magic Draught / Channel MP
         ├── ANIMATING    ──► Projectile Flight & Hit/Cloak Resolution
         ├── ENEMY_TURN   ──► AI Action + Timed Protego Parry Window (Space / Tap / Right-Click)
         └── ENDED        ──► Gauntlet Floo Rest Modal OR Match Summary Modal