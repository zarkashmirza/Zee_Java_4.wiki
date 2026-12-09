# Gameplay and Combat Mechanics

## Game Modes

### 1. 1v1 Quick Duel
- Select any of **6 named Ministry champions** or **Random Ministry Champion** from the opponent dropdown.
- Fight a single tactical match at `1.0x` standard stat scaling.

### 2. 3-Stage Atrium Gauntlet
- Battle through three consecutive faction rivals with escalating stat multipliers (`maxHealth`, `maxMagic`, and `spellPower` scaled by `0.94 + scaleMultiplier * 0.06`):
  - **Stage 1 — Atrium Perimeter:** `0.88x` multiplier
  - **Stage 2 — Fountain of Magical Brethren:** `1.00x` multiplier
  - **Stage 3 — Ministerial Chamber Boss:** `1.15x` multiplier
- **Floo-Hearth Rest Phase:** Clearing Stage 1 or Stage 2 restores:
  - **`+35%` Max HP**
  - **`+40%` Max MP**
  - **`+50%` Max Cloak Protection**

---

## Turn Economy

Each round consists of a **Player Turn** followed by an **Enemy Turn**:

| Player Action | Cost | Effect | Consumes Turn? |
| :--- | :--- | :--- | :--- |
| **Cast Spell** | Spell's MP cost (`15–70 MP`) | Fires selected spell from your 4-spell faction book | **Yes** |
| **Health Draught (`Q`)** | `1` Health Potion | Restores up to **`+45 HP`** (capped at Max HP) | **Yes** |
| **Magic Draught (`E`)** | `1` Magic Potion | Restores up to **`+45 MP`** (capped at Max MP) | **Yes** |
| **Channel MP (`R`)** | Free | Restores up to **`+25 MP`** (capped at Max MP) | **Yes** |
| **Timed *Protego* (`Space`)** | Up to **`15 MP`** | Deflects `100%` of incoming enemy spell damage during enemy flight | **Reaction (Enemy Turn)** |

---

## Combat Resolution Formulas

All combat math is implemented in `Wand.prototype.cast()` and `Duelist.prototype.takeDamage()` inside `js/models.js`:

### 1. Accuracy & Evasion
- Every spell starts from `BASE_ACCURACY = 80` plus its `accuracyMod` (`-10` to `+15`).
- Defender reflexes are reduced by their equipped cloak's `reflexPenalty`:
  $$\text{effectiveReflex} = \max(0,\ \text{defender.reflexes} - \text{defender.cloak.reflexPenalty})$$
  $$\text{evasionMod} = \text{round}\big((\text{effectiveReflex} - 50) \times 0.25\big)$$
  $$\text{finalAccuracy} = \text{clamp}(\text{spell.accuracy} - \text{evasionMod},\ 25,\ 96)$$
- If a Wand Core perk triggers, `finalAccuracy` can reach up to **`98%`**. A d100 roll (`1–100`) hits if `roll <= finalAccuracy`.

### 2. Spell Power, Wand Perks & Volatility
- Base spell damage scales with the caster's `spellPower`:
  $$\text{damageMultiplier} = 1 + (\text{caster.spellPower} - 50) \times 0.008 + \text{perkDamageBonus}$$
- **Volatility Roll:** A second d100 roll is checked against `spell.volatility`:
  - If `volRoll <= spell.volatility`, volatility triggers:
    - **65% chance (`Math.random() >= 0.35`):** Magical Surge (**`1.25×` damage**)
    - **35% chance (`Math.random() < 0.35`):** Magical Fizzle (**`0.82×` damage**)
- Final `rawDamage` is rounded and floored at a minimum of **`4`**.

### 3. Cloak Absorption & Durability Wear
When a spell lands unparried:
- **Absorption & Chip Damage:** Even a fully intact cloak allows at least **20% chip damage** through:
  $$\text{absorbed} = \min(\text{cloak.baseProtection},\ \text{rawDamage})$$
  $$\text{minChip} = \max(1,\ \text{round}(\text{rawDamage} \times 0.20))$$
  $$\text{netDamage} = \max(\text{minChip},\ \text{rawDamage} - \text{absorbed})$$
- **Cloak Wear:** Whenever `cloak.baseProtection > 0`, the cloak degrades by:
  $$\text{wear} = \max(1,\ \text{round}(\text{rawDamage} \times \text{cloak.wearRate}))$$

---

## Timed *Protego* Parry System

During `ENEMY_TURN`, enemy spells travel across the Atrium over **`1400 ms`**. A circular progress ring appears over the arena:
- **Parry Window Modes:**
  - **Normal:** `650 ms` sweet spot
  - **Relaxed:** `950 ms` sweet spot
- **Sweet Spot Calculation:**
  $$\text{sweetSpotStart} = \max\left(0.25,\ 1 - \frac{\text{parryWindowMs}}{1400} - 0.05\right), \quad \text{sweetSpotEnd} = 0.96$$
- **Outcomes:**
  - **Inside Sweet Spot (`PARRIED!`):** Spends up to `15 MP`, raises the cyan/gold *Protego* dome, negates **100% of damage (`0 DMG`)**, and increments your **Protego Deflections** stat.
  - **Outside Sweet Spot (`TOO EARLY!`):** Still consumes up to `15 MP` and locks out further parry attempts for that attack.
  - **Zero MP:** Displays `INSUFFICIENT MP FOR PROTEGO!` without locking out.

---

## Opponent AI Logic

On `ENEMY_TURN` (`CombatEngine.runEnemyTurn()`):
1. **Emergency Heal:** If `enemy.health / enemy.maxHealth < 0.35` and `enemy.healthPotions > 0`, the AI drinks a Health Draught (`+45 HP`).
2. **Mana Recovery:** If the AI cannot afford any spell in its spellbook, it drinks a Magic Draught (`+45 MP`) if available, or uses **Channel Reserves** (`+25 MP`).
3. **Spell Selection:** If the player has `<= 48 HP` and multiple spells are affordable, the AI prioritizes its highest-tier finisher spell; otherwise, it selects randomly among affordable spells.
4. **AI Counter-Parry:** When struck below `45% HP` with at least `15 MP`, the opponent has a **`24%` chance** to cast *Protego* (`15 MP`) and deflect the player's spell.