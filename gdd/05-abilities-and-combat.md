# Abilities and combat

## Decided

- **No limit on what you know.** A player is not limited to any number of skills, spells or abilities. They unlock
  more and more over the course of play.
- **A limited hotbar**, like Diablo or Path of Exile, with **at least 8 slots**.
- **The hotbar can be expanded.**
- **Cast from the menu.** Anything not on the hotbar can always be attempted from a menu.
- **A general pool.** There is a list of general abilities every crawler draws from. Some are **base** (available
  from the start); others are **unlocked during play**.
- **No built-in tilt.** Nothing forces a balance of offensive, defensive and supportive abilities. If a player
  only takes support abilities, that is their choice.
- **Abilities must be levelled.** Each one has its own level.
- Combat is framed around spells and abilities of three kinds (offensive, defensive, supportive), not around
  throwable items.

## How free-form play is — Decided

Players act through abilities, items and a set of world interactions (talk, use, combine, eat, wear). A rules
engine reacts to combinations nobody scripted. There is no typed free text, and no ability relies on voice chat
or a text box.

## Skills — Decided

- Skills are separate from abilities. A skill (for example explosives handling, or swimming) makes related
  abilities and actions stronger.
- Skills **level up by being used**.
- Skills can also be levelled with **skill points** and with **potions**.

## Ability levelling — Decided

Abilities level by being used, up to level 15, or 20 for a Primal.

## Stats — Decided

Strength, Dexterity, Constitution, Intelligence, Charisma. Stat points are assigned at each level-up.

## Numbers — Decided

Numbers are mostly percentages that scale with character level and stats; flat numbers are used sometimes. No
attack misses by design (Daka, 23 November 2026). The formulas are in [05a-scaling-math.md](05a-scaling-math.md)
(Proposed).

## Proposed

| Rule | Proposal |
| --- | --- |
| Starting hotbar | 8 slots: left click, right click, and six keys |
| Expanding it | +1 slot at set character levels, and from rare items or class perks; ceiling of 12 |
| Casting from the menu | Works, but takes longer to cast than a hotbar slot, so the hotbar still matters in a fight |
| Skill points | 1 per character level, spendable on any skill you have already used at least once |
| Skill cap | 15, or 20 for a Primal, the same as abilities |
| What a level gives | A stated improvement at every level (more damage, longer duration, shorter cooldown), with a bigger change at levels 5, 10 and 15 |
| How abilities are unlocked | Level-up choices, books and scrolls, trainers in faction towns, gear that carries an ability, quest rewards, achievements, race and class |
| Level-up choice | Each level: choose from a hand of abilities and skills drawn from the general pool and weighted by what you have been doing, plus stat points |
| Cost | Mana from Intelligence, plus a cooldown per ability; some abilities cost health or an item instead |

## Open

- What each stat does outside abilities (Proposed first pass in 05a-scaling-math.md).
- How many stat points per level, and how many choices are in the level-up hand.
- The base ability list, and the first set of unlockable ones.
- The skill list.
- Basic attacks: does every weapon have a free basic attack?
