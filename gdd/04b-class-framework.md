# How to build a class

A class is built from parts, in this order. Each part has a short menu, so a new class is mostly picking from
menus and then writing the fun bits. The full roster in `classes/` is written in this format, with the numbers from `05a-scaling-math.md`.

Status: the filters below are **Decided** (from Daka's notes of 17 November 2026). The menus and the template are
**Proposed**.

## The filters every class must pass — Decided

1. **It plays like an ARPG.** Every mechanic is something you see on screen and do with the mouse and hotbar:
   hits, projectiles, areas, auras, summons, placed objects, marks, movement. Nothing needs voice chat, typed
   text or talking to work.
2. **It only measures what the game can count.** Hits, kills, damage dealt and taken, abilities used, items used,
   time, distance, positions, health levels. "Staying silent" or "arguing" cannot be a rule.
3. **No vehicles.** Nothing that needs a drivable vehicle to be built or drawn.
4. **No joke classes.** Every class is worth picking and has a clear way to fight.
5. **The audience is not a class.** Any class earns viewers by doing big, splashy, outrageous things. No class is
   built around gaming the audience.
6. **No drawbacks for now, and nothing misses on its own** (Daka, 23 November 2026). Classes carry no built-in
   negatives; they may come back later. No ability has a built-in chance to miss or fizzle; chance effects only
   ever add something (an extra bounce, a crit). If drawbacks return, they must hurt while you are alive, never
   "you lose it when you die".
7. **Offers are earned by one lean, not by doing everything.** An *offered when* condition is one or two measures
   a player would hit by leaning that way for part of floors 1 and 2, never by completing a whole floor's worth of
   related activity.
8. **Taglines show the fantasy.** One line that shows what you do in a fight. No "X as a Y", no "X is a Y", no
   "X, but Y".
   - Bad: *The diner waitress as a seer.*
   - Good: *Keeps the party alive on bottomless coffee, and throws the pot when that fails.*
9. **Plain classes lean into being generic**, and the System AI belittles the choice every chance it gets.

## Step 1: pick the archetype

The archetype decides how the class plays. The theme only decides how it looks and what its abilities are called.

| Archetype | Plays like | Range | Toughness | Leans on |
| --- | --- | --- | --- | --- |
| Bruiser | Wades in, hits hard, heals off the hitting | Melee | High | Strength, Constitution |
| Duelist | Darts in, bursts one target, gets out | Melee | Low | Dexterity |
| Guardian | Holds the line, soaks damage, protects allies | Melee | Very high | Constitution |
| Caster | Big ranged spell damage, often in areas | Long | Low | Intelligence |
| Marksman | Steady ranged weapon damage, positioning | Long | Low to medium | Dexterity |
| Summoner | Fights through short-lived minions | Medium | Low | Intelligence, Charisma |
| Handler | Fights alongside permanent pets that level up, carry gear and can die | Medium | Medium | Charisma, Dexterity |
| Controller | Slows, stuns, roots, curses and zones | Medium | Medium | Intelligence |
| Healer | Keeps allies alive | Medium | Medium | Charisma, Intelligence |
| Enchanter | Makes allies stronger with buffs and auras | Medium | Medium | Charisma |
| Trapper | Wins by placing things: traps, turrets, explosives | Medium | Medium | Dexterity, Intelligence |

## Step 2: pick the theme

A real job with a fantasy flair, made one of three ways:

| Way | What it means | Example |
| --- | --- | --- |
| The job, fought literally | What the job really does becomes what you do to monsters | A toll collector who makes every monster pay to pass |
| Magic made of the job's stuff | A school of magic built from something mundane | A mage who shoots bees |
| The job's tool, in your hands | The tool becomes the weapon or focus | A crossing guard whose stop sign stops monsters |

Ask: what does this job actually do all day? Every ability must trace back to one of those things.

## Step 3: pick the hook

One rule that makes the class play differently from others with the same archetype. Each class names its hook
from this menu, then says exactly how it works for that class (for example "Hook: Stacks. Every sting adds
venom; at 10 the target bursts").

| Hook | How it works |
| --- | --- |
| Stacks | Hits add stacks to a target; at a number, something big happens |
| Meter | A bar that fills by doing something and is spent on a big move |
| Placed objects | Things you put on the ground: walls, traps, totems, booths |
| Minions | Short-lived creatures that fight for you |
| Pack | Permanent pets. The class adds pet slots beyond the default one, and its abilities give pets orders |
| Tame | Turn a weakened monster into a pet |
| Stance | Two modes you switch between, each changing your abilities |
| Charge-up | Hold to power up; release for more effect |
| Combo | Abilities get stronger used in a set order |
| Terrain | You change the floor: tar, ice, water, holes |
| Consume | Spend corpses, items or your own health for power |
| Link | Tie yourself to an ally or enemy and share what happens |

## Step 4: the class kit — Decided shape, Proposed details

"Ability" is the generic word for anything a class gives you: an attack, a movement, a spell, a summon, a stance.
A class is not limited in how many it can have. It **starts small and grows along its own logical path**.

### The starter kit at floor 3 (Decided: 4 abilities and a passive)

| Slot | What it is | Cost and cooldown |
| --- | --- | --- |
| **Passive** | Always on. Often how the class's own bar fills, or the rule behind the hook | — |
| **Primary** | The class's main way of attacking or acting. Used all the time, often on left click | Free or very cheap, no cooldown |
| **Signature** | Shows the hook in action | Mana or the class bar, short cooldown |
| **Answer** | Gets you out of trouble: defence, movement, or dealing with one threat | Mana, medium cooldown |
| **Big move** | Splashy, room-sized, the moment the audience roars | Mana or a full class bar, long cooldown |

A **defensive or movement option** must exist somewhere in the kit (usually the Answer), because survival comes
from moving.

### The path (Decided: the kit grows as the class levels)

- As the class levels, it **unlocks more abilities down its logical path**. Proposed: one new ability every 2 class
  levels, chosen from 2 options, so two players of the same class can grow apart.
- Each new ability deepens the hook or the job. Ask: "what else does this job do?"
- Write 4 path abilities for each class to start.

### Evolution (Decided: starter abilities grow into stronger versions)

When the class evolves into its tier 2 form, **each starter ability grows into a stronger, renamed version**, and
the path opens new abilities. Write the tier 2 name and one line per starter ability saying what it becomes.

### Resources (Decided)

- **Mana** is the default for everything. It regenerates on its own, faster with Intelligence.
- A class can add **one or more class bars** that fill by doing the class's thing (hits landed, damage taken, coins
  thrown) and are spent on its abilities.
- Some abilities cost **health** or an **item** instead, when that fits the job.
- Every ability states its cost and cooldown, and its numbers in the notation of `05a-scaling-math.md`: mostly a
  percentage of a stat that grows with level ("150% Str", "heal 8% Cha"), sometimes a flat number.

### Shapes (Decided)

Every ability names its shape from `00-how-it-plays.md`: melee hit, projectile, line or cone, shape at cursor, circle
around you, aura, dash or leap, summon or pet, placed object, ground effect, buff or debuff, channel. Status effects
come from the shared list on that page.

## Step 5: archetypes, including two at once (Decided)

A class has one archetype, or **two when the idea is really strong** (for example a crabber who sets crab traps and
also keeps crabs as pets: Trapper and Handler). With two, the kit must serve both: at least one starter ability for
each.

## Step 6: stats, skills, offer, tier 2

| Part | Menu |
| --- | --- |
| Stats | One primary, one secondary, from the archetype table |
| Skills | 2 to 4 skills the class boosts or grows faster |
| Offer measures | Placeholders for now. Daka has decided the game will silently track how players interact with the world on floors 1 and 2 (Project Zomboid style); the exact measures are designed once the classes have a clear through line |
| Tier 2 | A renamed stronger form that deepens the same hook. Never a different idea |

## The template

```
Name:
Tagline:            one line, shows the fight
Archetype:          one, or two if the idea is strong
Theme:              job + which of the three ways
Hook:               hook name, then how it works for this class
Resources:          mana, plus any class bar and how it fills
Passive:            name: effect
Primary:            name (shape, cost): effect
Signature:          name (shape, cost, cooldown): effect
Answer:             name (shape, cost, cooldown): effect
Big move:           name (shape, cost, cooldown): effect
Path:               4 abilities unlocked as the class levels, one line each
Stats:              primary / secondary
Skills:
Offered when:       the lean that earns it (placeholder until tracking is designed)
Tier 2:             name, and what each starter ability grows into
```
