# Scaling math — Proposed

Daka's rule (Decided, 23 November 2026): **numbers are mostly percentages that scale with the player's level and
stats. Flat numbers are used sometimes.** No attack misses by design: if an ability connects, it lands.

All numbers on this page are starting points for playtesting.

## The words used in every class

| Written as | Means |
| --- | --- |
| **150% Str** | 150% of your Base Damage, scaled by Strength. The same for Dex, Con, Int and Cha |
| **8% Cha heal** | Heals 8% of the target's maximum health, scaled by Charisma |
| **15% Con shield** | A shield worth 15% of the receiver's maximum health, scaled by Constitution |
| **+20% damage (Cha)** | A buff or debuff whose size scales with the stat in brackets |
| **12 mana, 6s** | Costs 12 mana, 6 second cooldown |
| **flat** | Does not scale. Used for counts (bounces, summons, stacks), ranges, durations and a few fixed effects |

## The formulas

| Thing | Formula | At level 1, stat 10 | At level 20, stat 40 |
| --- | --- | --- | --- |
| Base Damage | 10 + 4 × character level | 14 | 90 |
| Stat scaling | × (1 + 2% per point of the named stat) | × 1.2 | × 1.8 |
| Ability level | × (1 + 5% per ability level above 1) | × 1.0 | at ability level 10: × 1.45 |
| **Ability damage** | Base Damage × ability % × stat scaling × ability level | 150% Str: 25 | 150% Str, ability level 10: 352 |
| Healing and shields | % of the target's max health × (1 + 1.5% per point of the named stat) × ability level | 8% Cha heal: 9.2% | 8% Cha heal, ability level 10: 18.6% |
| Buffs and debuffs | listed % × (1 + 1% per point of the named stat) | +20% (Cha): +22% | +20% (Cha): +28% |
| Durations | listed seconds, +3% per ability level above 1 | 4s: 4s | 4s, ability level 10: 5.1s |

## Character numbers

| Thing | Formula |
| --- | --- |
| Maximum health | 40 + 8 × Constitution + 6 × character level |
| Maximum mana | 30 + 5 × Intelligence + 2 × character level |
| Mana regeneration | 1.5% of maximum mana per second, × (1 + 2% per point of Intelligence). Mana always refills on its own |
| Class bars | 0 to 100 unless the class says otherwise. Each class says what fills its bar and whether it drains |
| Summons and pets | Health and damage are a % of yours, stated by the ability. They scale as you do |

## Caps

| Thing | Cap |
| --- | --- |
| Damage reduction from all sources | 75% |
| Slow | 70% |
| Stun, freeze and root on the same monster | Each new one lasts half as long for 6 seconds after the last (stops endless lock-downs) |
| Bosses | Stuns and roots on bosses last a quarter as long |

## No inherent misses

- A projectile that touches a monster hits it. A melee swing that reaches a monster hits it.
- Chance is only ever upside: "40% chance to bounce again", never "40% chance to fail".
- Monsters can dodge only through their own abilities (an elite trait, a boss move), shown on screen.
