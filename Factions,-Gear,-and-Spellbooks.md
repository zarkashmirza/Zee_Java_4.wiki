# Factions, Gear, and Spellbooks

## Playable Factions

| Faction | Archetype | Max HP | Max MP | Spell Power | Reflexes | Potion Belt | Combat Theme Track |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Order of the Phoenix** | Resilient Defender | `155` | `115` | `54` | `58` | `4 HP` / `2 MP` | *Theme: Order of the Phoenix* |
| **Ministry Auror** | Agile Tactician | `138` | `125` | `60` | `70` | `3 HP` / `3 MP` | *Theme: Ministry Auror Corps* |
| **Death Eater** | High-Power Glass Cannon | `126` | `145` | `72` | `52` | `2 HP` / `4 MP` | *Theme: Death Eater Dark Mark* |

---

## Faction Spellbooks

All spells start from a **`80%` base accuracy** before applying the spell's `accuracyMod` and target evasion.

### Order of the Phoenix Spellbook
| Slot | Spell | Type | Base DMG | MP Cost | Accuracy Mod (Base Acc) | Volatility | Description |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `[1]` | **Expelliarmus** | Charm | `25` | `15` | `+15%` (`95%`) | `5%` | Signature disarming jet of scarlet light with pinpoint reliability. |
| `[2]` | **Impedimenta** | Charm | `20` | `15` | `+10%` (`90%`) | `5%` | Hindering jinx that slows and disrupts an opponent's stance. |
| `[3]` | **Diffindo** | Charm | `30` | `20` | `+10%` (`90%`) | `15%` | Precision severing charm capable of slicing through defenses. |
| `[4]` | **Bombarda Maxima** | Curse | `40` | `30` | `+10%` (`90%`) | `15%` | Explosive blasting curse that shatters stone and protective wards. |

### Ministry Auror Spellbook
| Slot | Spell | Type | Base DMG | MP Cost | Accuracy Mod (Base Acc) | Volatility | Description |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `[1]` | **Expelliarmus** | Charm | `25` | `15` | `+15%` (`95%`) | `5%` | Standard-issue Auror disarming charm with +15% accuracy. |
| `[2]` | **Stupefy** | Charm | `35` | `25` | `+10%` (`90%`) | `10%` | Concussive crimson stunner built for tactical containment. |
| `[3]` | **Reducto** | Curse | `50` | `40` | `0%` (`80%`) | `20%` | High-force solid-object blasting curse favored in Auror raids. |
| `[4]` | **Confringo** | Curse | `65` | `55` | `-5%` (`75%`) | `30%` | Seething explosive curse that erupts in scorching flames on impact. |

### Death Eater Spellbook
| Slot | Spell | Type | Base DMG | MP Cost | Accuracy Mod (Base Acc) | Volatility | Description |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| `[1]` | **Flipendo** | Jinx | `25` | `15` | `+10%` (`90%`) | `10%` | Sharp knockback jinx hurled with dark precision. |
| `[2]` | **Sectumsempra** | Curse | `45` | `35` | `+5%` (`85%`) | `25%` | Invisible slashing curse that rends protective cloaks. |
| `[3]` | **Crucio** | Unforgivable | `60` | `50` | `0%` (`80%`) | `35%` | Tormenting Unforgivable curse fueled by ruthless spell power. |
| `[4]` | **Fiendfyre** | Dark Curse | `80` | `70` | `-10%` (`70%`) | `45%` | Unruly cursed inferno—extreme volatility, devastating damage. |

---

## Wand Cores

| Wand Core | Passive Perk | Trigger Condition | Combat Bonus | Visual Wand Tip |
| :--- | :--- | :--- | :--- | :--- |
| **Phoenix Feather Core** | **Last Stand** | Caster `HP < 40%` | **`+15%` Accuracy**, **`+25%` Spell Damage** | Gold (`#fde047`) |
| **Dragon Heartstring** | **Overpower** | Caster `Spell Power >= 55` | **`+20%` Raw Damage** (always active for Aurors & Death Eaters) | Ember Orange (`#f97316`) |
| **Thestral Core** | **Death's Touch** | Accuracy `roll <= 25` | **`+5%` Accuracy**, **`+35%` Critical Damage Surge** | Emerald (`#34d399`) |

---

## Protective Cloaks

| Cloak | Max Protection | Reflex Penalty | Wear Rate | Rim Glow Color | Tactical Profile |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Travel Cloak** | `12` | `-2` | `25%` | Gold (`#d4af37`) | Maximizes evasion for high-reflex duelists. |
| **Auror Shield** | `20` | `-5` | `20%` | Cyan (`#38bdf8`) | Lowest wear rate (`20%`); balanced durability and agility. |
| **Dark Aura Ward** | `26` | `-9` | `30%` | Emerald (`#10b981`) | Highest initial protection pool at the cost of mobility. |

---

## Named Ministry Champions & Gauntlet Rosters

| Champion | Faction | Wand Core | Protective Cloak |
| :--- | :--- | :--- | :--- |
| **Bellatrix Lestrange** | Death Eater | Thestral Core | Dark Aura Ward |
| **Alastor "Mad-Eye" Moody** | Ministry Auror | Dragon Heartstring | Auror Shield |
| **Remus Lupin** | Order of the Phoenix | Phoenix Feather Core | Travel Cloak |
| **Kingsley Shacklebolt** | Ministry Auror | Phoenix Feather Core | Auror Shield |
| **Antonin Dolohov** | Death Eater | Dragon Heartstring | Dark Aura Ward |
| **Rufus Scrimgeour** | Ministry Auror | Dragon Heartstring | Travel Cloak |

### Gauntlet Stage Lineups (By Player Faction)
- **Order of the Phoenix:** Rufus Scrimgeour (`0.88x`) → Alastor Moody (`1.00x`) → Bellatrix Lestrange (`1.15x`)
- **Ministry Auror:** Remus Lupin (`0.88x`) → Antonin Dolohov (`1.00x`) → Bellatrix Lestrange (`1.15x`)
- **Death Eater:** Remus Lupin (`0.88x`) → Kingsley Shacklebolt (`1.00x`) → Alastor Moody (`1.15x`)