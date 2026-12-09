# Audio and Visual Pipeline

`Zee_Java_4` ships with **zero external MP3, WAV, PNG, or sprite-sheet files**. All graphics and sound effects are synthesized procedurally in real time at runtime.

---

## Procedural SVG Visual Pipeline (`index.html` & `js/sprites.js`)

### 1. The Ministry of Magic Atrium Stage (`#arena-svg`)
Constructed in five layered `<svg>` planes inside a `1000 × 390` viewBox:
1. **Peacock-Blue Celestial Ceiling (`#ceilingPeacock`):** Vaulted golden ceiling ribs (`#d4af37`) studded with twinkling gold runes and stars.
2. **Dark Green Glazed Tile Walls (`#emeraldWall`):** Flanked by left and right multi-tiered Ministry office galleries with warm amber windows.
3. **Emerald Floo Network Hearths (`#flooEmerald`):** Two arched fireplaces at `x = 205` and `x = 795` glowing with emerald flames behind each duelist.
4. **Fountain of Magical Brethren (`#goldStatue`):** Centered at `x = 500` beneath diagonal golden sunbeams (`#sunShaft`), featuring gilded wizard and witch statues and fountain water arcs.
5. **Obsidian-Emerald Marble Floor (`#marbleFloor`):** Perspective-converging floor tiles that ground the combat stage.

### 2. Custom Vector Duelist Rigs (`Sprites.buildDuelistMarkup`)
Each faction renders a bespoke multi-layered SVG rig mirrored horizontally (`transform="scale(-1, 1)"`) for opponents:
- **Order of the Phoenix:** Charcoal wizard robes with burnt-orange/crimson inner lining, sweater vest, scarlet-and-gold striped tie, tousled dark hair, and round spectacles.
- **Ministry Auror:** Slate-blue tactical trench coat with emerald-teal lapels, silver rune trim, high white collar, and gold Auror badge.
- **Death Eater:** Obsidian-black Victorian robes with emerald inner lining, shadowy emerald aura, fitted tunic, and wild dark curls.
- **Dynamic Equipment Indicators:** Equipped cloaks tint the outer robe trim (`#d4af37` Travel, `#38bdf8` Auror Shield, `#10b981` Dark Aura), while wand cores tint the glowing wand tip (`#fde047` Phoenix, `#f97316` Dragon, `#34d399` Thestral).

### 3. Combat Animations & Spell Projectiles
- **Lunge & Recoil:** `animateCast()` lunges the caster `27px` forward for `240ms`; `animateRecoil()` knocks the defender `25px` backward for `260ms` paired with a CSS viewport shake (`.arena-viewport.shake`).
- **Parabolic Spell Bolts:** `renderProjectile()` interpolates a glowing energy bolt along a sine-wave arc (`arcY = 212 - sin(progress * π) * 18`) color-coded by spell type (`Charm` gold, `Jinx` violet, `Curse` crimson, `Unforgivable` emerald, `Dark Curse` fiery orange).

---

## Procedural Web Audio API Engine (`js/audio.js`)

`MB.AudioEngine` creates a native `AudioContext` on the user's first click (`unlock()`) and drives both background music and layered sound effects:

### 4-Track Sequencer (`TRACKS`)
Every 4th beat automatically layers a sub-octave fifth harmony (`freq * 0.5`) beneath the melody note:

| Track Key | Screen / Faction | Tempo | Waveform | Musical Character |
| :--- | :--- | :---: | :---: | :--- |
| `main` | Overview, Cutscene & Setup | `560 ms` | `triangle` | Stately D-Dorian celesta overture |
| `order` | Arena (Order of the Phoenix) | `420 ms` | `triangle` | Heroic, resolute D-Major / Dorian anthem |
| `auror` | Arena (Ministry Auror) | `360 ms` | `sine` | Driving, tactical C-Minor pursuit ostinato |
| `deatheater` | Arena (Death Eater) | `520 ms` | `sawtooth` | Ominous low-register F♯ Phrygian Dominant motif |

### Procedural Sound Effects
- **Spell Casts (`playSpellSFX`):** Combines bandpass-filtered white noise buffers (`playNoiseBurst`) with exponential frequency sweeps tailored to spell tier—bright rising sine/triangle chimes for **Charms**, square-wave chirps for **Jinxes**, and low sawtooth sweeps (`180 Hz → 68 Hz`) for **Curses & Unforgivables**.
- ***Protego* Parry (`playParrySFX`):** Dual rising crystalline intervals (`784 Hz → 1318.5 Hz` and `1046.5 Hz → 1567.98 Hz`) on a successful deflection; low sawtooth buzz (`185 Hz → 115 Hz`) on a mistimed shield.
- **Impact & Draughts:** Low-pass noise thud + sawtooth drop (`145 Hz → 52 Hz`) on spell impact (`playImpactSFX`); ascending fifth chime (`440 Hz → 660 Hz → 880 Hz`) when drinking potions or channeling MP (`playPotionSFX`).