# How the game plays

This page describes one moment of play, from the player's hands outward. Every class, ability, monster and level
must work inside it. If an idea does not fit here, it does not fit the game.

**Decided.** Daka reviewed and rewrote this page on 22 November 2026.

## The screen and the hands

- **Isometric camera** above one crawler, Diablo/ POE2 style. 
- **The mouse does almost everything.** Left click moves you, and left-clicking a monster attacks it. The cursor is your aim: abilities fire toward the cursor, or land where the cursor is.
- **A hotbar** of at least 8 slots on the keyboard and mouse buttons. **(Decided)** Anything not on the hotbar can be
  cast from a menu, more slowly because it requires clicking. **(Decided)**
- **A dodge** on the spacebar: a short roll with a cooldown, for everyone.
- **Potions** on their own keys. Typically these use the numbers
- **No dialogue choices in a fight, Enemies can talk and have texts boxes, so can the AI** **(Decided)**

## What a fight looks like

- **Real time and fast.** Nothing pauses, nothing takes turns. A fight can lasts seconds or minutes.
- **Monsters come in mixed packs**, usually 5 to 30 at once, mixing small fodder with a few tougher ones. You fight crowds far more often than single enemies.
- **Elites** lead some packs: tougher, marked on screen, carrying visible traits. **(Decided: marked)**
- **Bosses** fight alone or with adds, and show their big attacks on the floor before they land (red areas to
  step out of).
- **You survive by moving.** Stepping out of red areas, kiting, dodging. Standing still is a choice some classes make on purpose (guardians, turrets: a turret is a placed object that attacks monsters on its own), not the default. There are defenses and defensive abilities accross classes
- **Targeting is loose.** Typically spells/abilities dont lock-on but some will have auto targeting and you can choose individual monsters by clicking them, or some key + click to grab a select group.
  Abilities hit whatever is in their shape: a line, a cone, a circle at the cursor, a circle around you, or the monster under the cursor when you click it.
- **Timing is generous.** Nothing needs split-second reactions like a fighting game's parry window. "When you are hit" and "for the next 3 seconds" are fine; "press it the instant the blow lands" is not.

## The shapes every ability is made from

Every ability in the game is built from these. A class's theme decides what they look like, never how they work.

| Shape             | What it is                                                  | Example                             |
| ----------------- | ----------------------------------------------------------- | ----------------------------------- |
| Melee hit         | A swing or strike in front of you                           | A cleaver chop                      |
| Projectile        | Flies toward the cursor; may pierce, bounce, split or chain | A thrown coin that ricochets        |
| Line or cone      | Hits everything in a strip or wedge in front of you         | A spray of hot water                |
| Shape at cursor   | Lands where you point                                       | A pothole opening under a pack      |
| Circle around you | A burst centred on you                                      | A shoulder slam                     |
| Aura              | A circle that follows you and works constantly              | A song that speeds up allies        |
| Dash or leap      | Moves you, often hitting along the way                      | A slide into second base            |
| Summon or pet     | Something that fights on its own                            | A goat that rams                    |
| Placed object     | Something you put on the floor: trap, wall, turret, totem   | A sandbag wall                      |
| Ground effect     | Changes a patch of floor for a while                        | A grease slick                      |
| Buff or debuff    | A status put on an ally or a monster                        | A haircut that makes an ally faster |
| Channel           | Hold the key to keep it going                               | A fire hose                         |

## Status effects

Shared by every class, so effects stack and combine in readable ways.

| On monsters                            | On allies                     |
| -------------------------------------- | ----------------------------- |
| Burn, Bleed, Poison (damage over time) | Haste (faster)                |
| Chill, Freeze                          | Fortify (less damage taken)   |
| Slow, Root, Stun, Knockback, Pull      | Shield (absorbs damage)       |
| Vulnerable (takes more damage)         | Empower (deals more damage)   |
| Weakened (deals less damage)           | Regenerate (heals over time)  |
| Wounded (heals less)                   | Cleanse (removes bad effects) |

## Resources

- **Health.** Run out and you die, for good. **The game has permadeath~ish because maybe some gods, classes or abilities can prevent when you might die but in general if you die you die.**
- **Mana.** Pays for most abilities. Comes from Intelligence and refills over time. Every class uses it. Grows on its own, boosted by int
- **Cooldowns.** Spells and abilities have cooldowns.
- **A class resource**, for some classes: additional bar(s) that fills by doing the class's thing (hits landed, damage taken, coins thrown) and is spent on its abilities. Mana stays the default.

## A party in a fight

- Up to **6**, players- NPC companions dont count to this limit.
- Healing and buffs reach allies by range or aura. No clicking on tiny party frames mid-fight.
- In general there isnt friendly fire but some abilities may warn that they can effect team mates, players who are fighting each other can hurt each other with all abilities(PvP).

## Around the fights

- Loot drops on the floor and is picked up by walking over it or clicking it. In general at levels 1 and 2 where there arent classes, your loot will dictate what your spells and abilities are
- Safe rooms: no fighting, loot boxes open here, your mentor lives here and can guide you. ****
- The System AI comments over the top of everything. It is snarky constantly and will "attack" the players choices

## What this rules out

| Does not work                                                       | Why                                            | Works instead                                          |
| ------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------------ |
| Exact timing ("parry the instant it swings")                        | Real time, online, loose controls              | "For the next 2 seconds, the next hit against you..."  |
| Turns or replays ("make it repeat its last attack")                 | Nothing is turn-based                          | "For 4 seconds its attacks hit its neighbours instead" |
| Fine geometry puzzles ("bank a ball behind the target, then lunge") | Too fiddly in a crowd                          | A projectile that bounces automatically                |
| Vehicles and riding                                                 | Too big to build                               | A tool or prop carried in your hands                   |
| Talking, typing, choosing words                                     | You have to actively fight, you cant also type | —                                                      |
| One trick as a whole class                                          | A class needs several ways to fight            | A full kit (see the class framework)                   |

## What is tracked

Based on our classes the game will need to silently track when players are interacting with the world in ways that might be related to classes. This is important when the players reach the 3rd floor of the dungeon because it will influence their class decisions. The Mall floor 1 gives us loads of opportunities to have the players gain equipment, interact with different elements, spells, types of enemies, build things, get hurt, save each other. The various stores and areas in and around our mall can provide players all sorts of interaction points. In this way I think we pull a little bit from Project Zomboid letting players interact and explore when they arent fighting.. if they choose. 
So once we have a good through line of our classes we can go back and look at cool things that we can track from our players to later unlock those classes. 
