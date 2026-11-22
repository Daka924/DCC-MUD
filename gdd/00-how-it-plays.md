# How the game plays

This page describes one moment of play, from the player's hands outward. Every class, ability, monster and level
must work inside it. If an idea does not fit here, it does not fit the game.

Lines marked **Decided** come from Daka. Everything else is **Proposed**, waiting on Daka's check.

## The screen and the hands

- **Isometric camera** above one crawler, Diablo style. **(Decided)**
- **The mouse does almost everything.** Left click moves you, and left-clicking a monster attacks it. The cursor is
  your aim: abilities fire toward the cursor, or land where the cursor is.
- **A hotbar** of at least 8 slots on the keyboard and mouse buttons. **(Decided)** Anything not on the hotbar can be
  cast from a menu, more slowly. **(Decided)**
- **A dodge** on the spacebar: a short roll with a cooldown, for everyone.
- **Potions** on their own keys.
- **No text box, no voice, no dialogue choices in a fight.** **(Decided)**

## What a fight looks like

- **Real time and fast.** Nothing pauses, nothing takes turns. A fight lasts seconds, not minutes.
- **Monsters come in packs**, usually 5 to 30 at once, mixing small fodder with a few tougher ones. You fight
  crowds far more often than single enemies.
- **Elites** lead some packs: tougher, marked on screen, carrying visible traits. **(Decided: marked)**
- **Bosses** fight alone or with adds, and show their big attacks on the floor before they land (red areas to
  step out of).
- **You survive by moving.** Stepping out of red areas, kiting, dodging. Standing still is a choice some classes
  make on purpose (guardians, turrets), not the default.
- **Targeting is loose.** There is no lock-on and no picking one monster out of a crowd from across the room.
  Abilities hit whatever is in their shape: a line, a cone, a circle at the cursor, a circle around you, or the
  monster under the cursor when you click it.
- **Timing is generous.** Nothing needs split-second reactions like a fighting game's parry window. "When you are
  hit" and "for the next 3 seconds" are fine; "press it the instant the blow lands" is not.

## The shapes every ability is made from

Every ability in the game is built from these. A class's theme decides what they look like, never how they work.

| Shape | What it is | Example |
| --- | --- | --- |
| Melee hit | A swing or strike in front of you | A cleaver chop |
| Projectile | Flies toward the cursor; may pierce, bounce, split or chain | A thrown coin that ricochets |
| Line or cone | Hits everything in a strip or wedge in front of you | A spray of hot water |
| Circle at cursor | Lands where you point | A pothole opening under a pack |
| Circle around you | A burst centred on you | A shoulder slam |
| Aura | A circle that follows you and works constantly | A song that speeds up allies |
| Dash or leap | Moves you, often hitting along the way | A slide into second base |
| Summon or pet | Something that fights on its own | A goat that rams |
| Placed object | Something you put on the floor: trap, wall, turret, totem | A sandbag wall |
| Ground effect | Changes a patch of floor for a while | A grease slick |
| Buff or debuff | A status put on an ally or a monster | A haircut that makes an ally faster |
| Channel | Hold the key to keep it going | A fire hose |

## Status effects

Shared by every class, so effects stack and combine in readable ways.

| On monsters | On allies |
| --- | --- |
| Burn, Bleed, Poison (damage over time) | Haste (faster) |
| Chill, Freeze | Fortify (less damage taken) |
| Slow, Root, Stun, Knockback, Pull | Shield (absorbs damage) |
| Vulnerable (takes more damage) | Empower (deals more damage) |
| Weakened (deals less damage) | Regenerate (heals over time) |
| Wounded (heals less) | Cleanse (removes bad effects) |

## Resources

- **Health.** Run out and you die, for good. **(Decided: permadeath)**
- **Mana.** Pays for most abilities. Comes from Intelligence and refills over time. Every class uses it.
- **Cooldowns.** Bigger abilities wait longer between uses.
- **A class resource**, for some classes: a second bar that fills by doing the class's thing (hits landed, damage
  taken, coins thrown) and is spent on its strongest abilities. Mana stays the default.

## A party in a fight

- Up to **6**, players and NPC companions. **(Decided)**
- Healing and buffs reach allies by range or aura. No clicking on tiny party frames mid-fight.
- No friendly fire, except between players who are fighting each other (PvP).

## Around the fights

- Loot drops on the floor and is picked up by walking over it or clicking it.
- Safe rooms: no fighting, loot boxes open here. **(Decided)**
- The System AI comments over the top of everything. **(Decided)**

## What this rules out

| Does not work | Why | Works instead |
| --- | --- | --- |
| Picking one monster in a crowd from afar ("stamp the brute at the back") | No lock-on | Hit the monster under the cursor, or whatever is first in a line |
| Exact timing ("parry the instant it swings") | Real time, online, loose controls | "For the next 2 seconds, the next hit against you..." |
| Turns or replays ("make it repeat its last attack") | Nothing is turn-based | "For 4 seconds its attacks hit its neighbours instead" |
| Fine geometry puzzles ("bank a ball behind the target, then lunge") | Too fiddly in a crowd | A projectile that bounces automatically |
| Vehicles and riding | Too big to build | A tool or prop carried in your hands |
| Talking, typing, choosing words | No text box in a fight | — |
| One trick as a whole class | A class needs several ways to fight | A full kit (see the class framework) |
