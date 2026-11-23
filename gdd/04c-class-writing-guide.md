# Class writing guide

A complete brief for writing new classes for this game. It is written so it can be handed to another writer or
AI model with no other context. Everything here is how the classes in `04a-class-list.md` were made, updated on 23 November 2026 with the full class kit.

---

## 1. The game, in what matters for classes

- **What it is.** A Diablo / Path of Exile style isometric pixel-art ARPG, played online by 2 to 20 friends in one
  shared dungeon. Players are ordinary people dropped into a televised death dungeon. They survive floor by floor,
  turn into something absurd and powerful, and play to an alien audience.
- **The setting.** Real New Jersey places twisted into dungeon floors: the American Dream mall, the Pine Barrens,
  the Shore, the I-95 between New York, Newark and Philadelphia. Jersey attitude is welcome everywhere.
- **The System AI.** The dungeon's host and narrator. A sardonic showman who plays favourites, wants to see messed-up
  things happen, and makes jokes at the player's expense in names, descriptions, quests and rewards.
- **Permadeath, mostly.** When a crawler dies, it is gone unless something it has (a race, class or ability) brings
  it back.
- **How a crawler grows.** On floors 1 and 2 there are no classes. Players learn skills and abilities from what they
  use and find, and level up. On reaching **floor 3** each player is offered **10 classes**, chosen from what they
  did on floors 1 and 2. Later floors offer an upgrade to a stronger tier.
- **Abilities.** "Ability" means anything you can do: attacks, movement, spells, summons. Players can know any
  number and put them on a hotbar of 8 or more slots. Abilities level up as they are used. A class starts with **4
  abilities and a passive**, and unlocks more as it levels.
- **Stats.** Strength, Dexterity, Constitution, Intelligence, Charisma.
- **Pets.** Anyone can adopt one pet if they find one. Pet classes add slots.

## 1b. How a fight plays

Read this before writing anything. Every class must work inside it.

- **Controls.** Isometric camera above one crawler, like Diablo and Path of Exile 2. Left click moves and attacks.
  The cursor is your aim: abilities fire toward it or land where it points. A hotbar of 8 or more slots, a dodge
  roll on spacebar, potions on the number keys.
- **Targeting.** Most abilities hit whatever is in their shape (a line, a cone, a shape at the cursor, a circle
  around you). Some auto-target. You can also click a single monster to target it, or hold a key and click to grab
  a group.
- **Fights** are real time: seconds or minutes, never turns. Monsters come in mixed packs of 5 to 30, with elites
  that are marked on screen and carry visible traits, and bosses that show their big attacks on the floor before
  they land.
- **You survive by moving**: stepping out of red areas, kiting, dodging. Every class has defences of some kind.
  Some choose to stand still on purpose (guardians, turrets).
- **Timing is generous.** "For the next 3 seconds" is fine; "press it the instant the blow lands" is not.
- **Resources.** Health (death is permanent, mostly). Mana pays for most abilities and regenerates, faster with
  Intelligence. Cooldowns on everything bigger than a basic attack. Some classes add their own bars.
- **Parties** of up to 6 players; NPC companions and pets do not count toward that. Healing and buffs reach allies by
  range or aura, never by clicking party frames. No friendly fire, except abilities that warn they can hit
  teammates, and in player-versus-player fights.
- **Enemies and the System AI can talk** in text boxes. Players never type or choose dialogue in a fight, because
  they are busy fighting.

### Ability shapes

Every ability is built from one of these: melee hit, projectile (may pierce, bounce, split, chain), line or cone,
shape at cursor, circle around you, aura, dash or leap, summon or pet, placed object (trap, wall, turret, totem),
ground effect, buff or debuff, channel (hold to keep it going).

### Status effects

On monsters: burn, bleed, poison, chill, freeze, slow, root, stun, knockback, pull, vulnerable (takes more damage),
weakened (deals less), wounded (heals less). On allies: haste, fortify (takes less damage), shield, empower (deals
more), regenerate, cleanse.

### What does not work

| Does not work | Works instead |
| --- | --- |
| Exact timing ("parry the instant it swings") | "For the next 2 seconds, the next hit against you..." |
| Turns or replays ("make it repeat its last attack") | "For 4 seconds its attacks hit its neighbours instead" |
| Fine geometry puzzles ("bank a ball behind the target, then lunge") | A projectile that bounces automatically |
| Vehicles and riding | A tool or prop carried in your hands |
| Typing or choosing words | — |
| One trick as a whole class | A full kit |

## 2. What a class is

Every class is **a real-world job with a fantasy flair**. Each one is a real part of the game with real strengths
and real weaknesses, however absurd it looks.

The class list covers the whole range from **outlandish** (a mage who shoots bees) to **painfully plain** (a regular
guy with a sword). Most sit in between: a recognisable job, played straight as a fighting style.

## 3. The rules every class must pass

These are the designer's rules. A class that breaks any of them is rejected.

1. **It plays like an ARPG.** Every mechanic is something you see on screen and do with the mouse and hotbar, built
   from the ability shapes in section 1b. Nothing needs voice chat, typing or dialogue choices to work.
2. **It has real ways to fight.** A full starter kit: a primary attack, a signature, an answer and a big move, plus
   a passive. Never one trick.
3. **It only measures what the game can count.** Hits, kills, damage dealt and taken, abilities used, items used or
   crafted, time, distance, positions, health levels, pets, reputation, achievements. Never "stays silent",
   "argues", "is polite", "tells a story".
4. **No vehicles.** Nothing that needs a drivable vehicle or mount to work or to be drawn.
5. **No joke classes.** If a class would not be worth picking, it is not finished.
6. **Not built on the audience.** Every class earns viewers by doing big, splashy, outrageous things. No class is
   about gaining viewers, followers or fame as its mechanic.
7. **Drawbacks hurt while you are alive.** "You lose it when you die" is not a drawback: you lose everything when
   you die. A drawback must matter in fights.
8. **Offers ask for one lean.** The condition that earns a class is something a player would do by leaning that way
   for part of floors 1 and 2. Never "complete everything related to X on the floor". Write it as a short
   placeholder; exact tracked measures are designed later.
9. **Taglines show the fight.** One line, in the present tense, showing what you do. Never "X as a Y", "X is a Y",
   "X, but Y", "a Y who is also an X", "part X, part Y". No paragraphs.
10. **Plain classes lean into being generic.** The System AI belittles anyone who picks one.
11. **Original names only.** Do not reuse class, ability or race names from the novels this game is inspired by,
    or from any other game. Use the jobs, not their names.
12. **The joke has teeth.** Every ability traces back to something the real job actually does, all day, every day.
    If you cannot say which part of the job an ability comes from, cut it.

## 4. How to build a class, step by step

### Step 1: pick the archetype

The archetype decides how the class plays. The theme only decides how it looks.

| Archetype | Plays like | Range | Toughness | Stats it leans on |
| --- | --- | --- | --- | --- |
| Bruiser | Wades in, hits hard, heals off the hitting | Melee | High | Strength, Constitution |
| Duelist | Darts in, bursts one target, gets out | Melee | Low | Dexterity |
| Guardian | Holds the line, soaks damage, protects allies | Melee | Very high | Constitution |
| Caster | Big ranged spell damage, often in areas | Long | Low | Intelligence |
| Marksman | Steady ranged weapon damage, positioning | Long | Low to medium | Dexterity |
| Summoner | Fights through short-lived minions | Medium | Low | Intelligence, Charisma |
| Handler | Fights alongside permanent pets that level up and can die | Medium | Medium | Charisma, Dexterity |
| Controller | Slows, stuns, roots, curses and zones | Medium | Medium | Intelligence |
| Healer | Keeps allies alive | Medium | Medium | Charisma, Intelligence |
| Enchanter | Makes allies stronger with buffs and auras | Medium | Medium | Charisma |
| Trapper | Wins by placing things: traps, turrets, explosives | Medium | Medium | Dexterity, Intelligence |

Check the archetype against the abilities when you are done. If a "Healer" mostly does damage, it is in the wrong
archetype.

### Step 2: pick the job, and how it turns into a fantasy

Choose a real job. Then pick one of three ways to make it a class:

| Way | What it means | Example |
| --- | --- | --- |
| The job, fought literally | What the job really does becomes what you do to monsters | A toll collector who makes every monster pay to cross a line |
| Magic made of the job's stuff | A school of magic built from something mundane | A mage who shoots bees; a mage who tears up the road into potholes and tar |
| The job's tool, in your hands | The tool becomes the weapon or focus | A crossing guard whose stop sign freezes a whole lane |

Then write down **four or five things the job really does all day**. Each starter ability comes from one of them.

Example, toll collector: takes money from everyone who passes; sits in a booth; waves people into the fast lane.
Abilities: a line that damages monsters each time they cross it; a booth that blocks all damage; a lane that speeds
allies and slows monsters.

Where to find good jobs:
- Jobs everyone has seen: retail, food service, delivery, office, trades, healthcare, schools, security,
  entertainment, sport, government counters, cleaning, funeral care.
- Jobs with a tool everyone recognises: stop sign, box cutter, mop, stapler, ladle, mic, whistle, net, leash.
- Jobs with a famous complaint or stereotype: the slow DMV clerk, the pushy salesman, the HOA enforcer. The
  stereotype becomes the mechanic.
- New Jersey and Tri-State jobs: diner cook, Shore lifeguard, boardwalk game operator, toll collector, rooftop
  pigeon keeper, fireworks seller.

### Step 3: pick the hook

One rule that makes this class play differently from others with the same archetype. Name the hook from this menu,
then say exactly how it works for this class. For example: *"Hook: Stacks. Every sting adds venom; at 10 the target
bursts."*

| Hook | How it works |
| --- | --- |
| Stacks | Hits add stacks to a target; at a number, something big happens |
| Meter | A bar that fills by doing something and is spent on a big move |
| Placed objects | Things you put on the ground: walls, traps, totems, booths |
| Minions | Short-lived creatures that fight for you |
| Pack | Permanent pets; the class adds pet slots and gives pets orders |
| Tame | Turn a weakened monster into a pet |
| Stance | Two or more modes you switch between, each changing your abilities |
| Charge-up | Hold to power up; release for more effect |
| Combo | Abilities get stronger used in a set order or condition |
| Terrain | You change the floor: tar, ice, water, holes, grease |
| Consume | Spend corpses, items, stolen buffs or your own health for power |
| Link | Tie yourself to an ally or enemy and share what happens to them |

Spread hooks out: within one archetype, avoid giving most classes the same hook.

### Step 4: build the kit

"Ability" is the generic word for anything a class gives you: an attack, a movement, a spell, a summon, a stance.
A class is not limited in how many it can have. It **starts small and grows along its own logical path**.

#### The starter kit at floor 3 (Decided: 4 abilities and a passive)

| Slot | What it is | Cost and cooldown |
| --- | --- | --- |
| **Passive** | Always on. Often how the class's own bar fills, or the rule behind the hook | — |
| **Primary** | The class's main way of attacking or acting. Used all the time, often on left click | Free or very cheap, no cooldown |
| **Signature** | Shows the hook in action | Mana or the class bar, short cooldown |
| **Answer** | Gets you out of trouble: defence, movement, or dealing with one threat | Mana, medium cooldown |
| **Big move** | Splashy, room-sized, the moment the audience roars | Mana or a full class bar, long cooldown |

A **defensive or movement option** must exist somewhere in the kit (usually the Answer), because survival comes
from moving.

#### The path (Decided: the kit grows as the class levels)

- As the class levels, it **unlocks more abilities down its logical path**. Proposed: one new ability every 2 class
  levels, chosen from 2 options, so two players of the same class can grow apart.
- Each new ability deepens the hook or the job. Ask: "what else does this job do?"
- Write 4 path abilities for each class to start.

#### Evolution (Decided: starter abilities grow into stronger versions)

When the class evolves into its tier 2 form, **each starter ability grows into a stronger, renamed version**, and
the path opens new abilities. Write the tier 2 name and one line per starter ability saying what it becomes.

#### Resources (Decided)

- **Mana** is the default for everything. It regenerates on its own, faster with Intelligence.
- A class can add **one or more class bars** that fill by doing the class's thing (hits landed, damage taken, coins
  thrown) and are spent on its abilities.
- Some abilities cost **health** or an **item** instead, when that fits the job.
- Every ability states its cost and roughly how long its cooldown is (none, short, medium, long).

#### Shapes (Decided)

Every ability names its shape from section 1b: melee hit, projectile, line or cone, shape at cursor, circle
around you, aura, dash or leap, summon or pet, placed object, ground effect, buff or debuff, channel. Status effects
come from the shared list in section 1b.

### Step 5: one archetype, or two

A class has one archetype, or **two when the idea is really strong** (for example a crabber who sets crab traps and
also keeps crabs as pets: Trapper and Handler). With two, the kit must serve both: at least one starter ability for
each.

Ability rules:
- Name every ability after something from the job (a phrase, a tool, a sign, a procedure). One to three words.
- Say what it does in plain game terms: its shape, what it does (damage, a status effect, heal, shield, summon),
  its cost and cooldown, and a number where it matters (seconds, tiles, how many hits).
- Placeholder numbers: 2 to 5 seconds for crowd control, 3 to 8 seconds for buffs, 8 to 30 seconds for summons.

### Step 6: fill in the rest

| Part | How to fill it |
| --- | --- |
| Stats | One primary and one secondary, matching the archetype table |
| Skills | 2 to 4 skills the class boosts or grows faster. Use plain names: fire magic, earth magic, sound magic, death magic, holy magic, nature magic, time magic, sleep magic, control magic, curses, healing, summoning, runes, music, light blades, heavy weapons, ranged weapons, aim, unarmed, shields, armour, stealth, traps, tricks, explosives, crafting, cooking, swimming, mapping, animal handling, leadership, endurance, poison, whips |
| Drawback | Pick one type: a stat cap; weakness to one damage type; weaker on one kind of terrain; abilities cost health; cannot use one gear type; a shop or faction penalty; a mechanic limit (needs a straight line, must stand still, slows you after use). Make it come from the job too, when possible |
| Offered when | A short placeholder describing the lean: "used poison a lot", "kept a pet alive", "built things in the hardware store". The game tracks how players interact with the world on floors 1 and 2; exact measures come later |
| Tier 2 | A renamed stronger form that deepens the same hook. Never a different idea. One line per starter ability saying what it grows into |

## 5. Tone and writing style

- **Taglines** show the fantasy in one line. Good examples from the list:
  - *Plants a booth in the road and makes every monster pay to pass.*
  - *Opens a palm and lets the swarm out.*
  - *Gets bigger every rep and throws monsters like plates.*
  - *Makes monsters take a number and wait their turn to live.*
  - *Walks into the fight with six leashes in one hand.*
  - *Smuggles crates across the state line and lights the fuse under everything.*
- **Bad taglines**, never write these: *The diner waitress as a seer.* *A lawyer who is also a paladin.* *Part
  bouncer, part golem.* *Customer service, but make it holy.*
- **Class names** usually follow one of these shapes: `[Job] [Fantasy role]` (Toll Booth Warden, Funeral Director
  Necromancer), `[Thing]-mancer` or `[Thing] Mage` (Asphaltomancer, Bee Mage), or the job played straight
  (Rooftop Pigeon Keeper). Plain classes have deliberately bland names.
- **Tier 2 names** are bigger and grander versions of the first: Toll Booth Warden becomes Turnpike Authority; Bee
  Mage becomes Hive Archon.
- **Jokes** live in names, taglines and ability names, never in the mechanics' fairness. The effects are always
  stated plainly.
- **Satire is welcome.** A class can say something cynical about the real job.
- **Write plainly.** Short sentences. No filler, no "unleash", "harness", "embrace", "wield the power of".

## 6. Ideas from other sources that shape classes

From the source novels' patterns (used as patterns only, never as names):
- Ordinary professions become real battle roles: pest control becomes chemical warfare; plumbing becomes water
  and pipe control.
- A class is a package: skills, stat changes, abilities, a real penalty, sometimes special access.
- Classes are offered because of what the player did, including odd or gross things.
- Classes upgrade into renamed, stronger forms that build on the same idea (an ice caster adds earth, then wind).
- Power is often held through others: pets, followers, minions.
- Bodies carry cost: changing shape should hurt or limit you.

From other games:
- **Draw Steel:** each class builds its own resource during a fight by doing its signature thing. The Meter hook
  is this.
- **Diablo IV:** each class has one system of its own on top of its abilities. The hook is this.
- **Diablo III and Last Epoch:** abilities change how they work as they level, so two players' versions differ.
  Write abilities so they have obvious upgrade directions.
- **Grim Dawn:** two parts combine into one named class.
- **Final Fantasy Tactics:** classes have clear, visible unlock paths.

## 7. Coverage target

Aim for about 150 classes in total, spread so every archetype is well served:

| Archetype | Target count | Already written |
| --- | --- | --- |
| Bruiser | 14 | 2 |
| Duelist | 14 | 1 |
| Guardian | 14 | 4 |
| Caster | 16 | 4 |
| Marksman | 14 | 1 |
| Summoner | 13 | 4 |
| Handler | 13 | 3 |
| Controller | 14 | 5 |
| Healer | 14 | 2 |
| Enchanter | 12 | 3 |
| Trapper | 12 | 2 |
| Plain | 4 | 2 |

Already written: Gym Bro Berserker, Repo Knight, Overnight Stocker Assassin, Toll Booth Warden, Bouncer Golem,
Personal Injury Paladin, Customer Service Martyr, Dirty Water Pyromancer, Asphaltomancer, Bee Mage, Podcast Host
Seer, Skee-Ball Sharpshooter, Funeral Director Necromancer, Wedding Planner Summoner, Influencer Lich, Mall Santa
Warlord, Dog Walker Packmaster, Exotic Pet Shop Clerk, Rooftop Pigeon Keeper, HOA Inquisitor, DMV Clerk
Chronomancer, Crossing Guard Sentinel, Mattress Salesman Dreamweaver, Auctioneer Hexer, Diner Oracle, Lifeguard
Templar, Tattoo Artist Runecarver, Wedding Band Bard, Union Steward Warlock, Boardwalk Carny Trickster, Fireworks
Stand Operator, Regular Guy With a Sword, Wizard (Basic). Do not repeat these jobs.

Within each archetype, mix: a few outlandish, most grounded, and use different hooks and different jobs.

## 8. Output template

Write every class in exactly this format:

```
**[Class Name]** — *[Tagline]*
- Archetype: [one of the 11, or two joined with +]
- Theme: [job] · [literally / magic of its stuff / tool in hand]
- Hook: [hook name]. [How it works for this class]
- Resources: [mana, plus any class bar and how it fills]
- Passive **[Name]**: [effect]
- Primary **[Name]** ([shape], [cost]): [effect]
- Signature **[Name]** ([shape], [cost], [cooldown]): [effect]
- Answer **[Name]** ([shape], [cost], [cooldown]): [effect]
- Big move **[Name]** ([shape], [cost], [cooldown]): [effect]
- Path: **[Name]**: [effect] · **[Name]**: [effect] · **[Name]**: [effect] · **[Name]**: [effect]
- Stats: [primary] / [secondary]. Skills: [2 to 4]
- Drawback: [one line]
- Offered when: [the lean, as a short placeholder]
- Tier 2: **[Name]**. [Starter ability] becomes **[New name]**: [what changes]. (One line each for all four.)
```

## 9. Worked examples

**Bee Mage** — *Opens a palm and lets the swarm out.*
- Archetype: Caster
- Theme: beekeeper · magic of its stuff
- Hook: Stacks. Every sting adds venom; at 10 stacks the target swells and bursts, damaging everything near it.
- Resources: mana, plus Honey, a bar that fills with each burst.
- Passive **Hive Mind**: your swarms share stacks; a monster stung by two swarms gains venom twice as fast.
- Primary **Sting** (projectile, free): a fast stream of bees toward the cursor, one venom stack per hit.
- Signature **Swarm** (summon, mana, short): a cloud of bees that chases the monster under the cursor, or the
  nearest one, for 8 seconds.
- Answer **Hive Armour** (buff on self, mana, medium): bees cover you for 5 seconds; you take 30% less damage and
  sting anything that hits you.
- Big move **Queen** (summon, full Honey bar, long): a giant queen hovers over you for 10 seconds, releasing a swarm
  every second.
- Path: **Smoker**: a cone of smoke that slows monsters and doubles venom stacks on them · **Royal Jelly**: spend
  Honey to heal yourself and nearby allies · **Drone Line**: bees fly in a line, piercing everything · **Apiary**: a
  placed hive that fires stings on its own.
- Stats: Intelligence / Dexterity. Skills: nature magic, poison.
- Drawback: fire damage hurts you 50% more and kills your swarms.
- Offered when: used poison a lot, or kept an insect pet.
- Tier 2: **Hive Archon**. Sting becomes **Killer Bees** (every hit adds 2 stacks). Swarm becomes **Plague**
  (bursting targets release a new swarm). Hive Armour becomes **Living Hive** (stings also slow). Queen becomes
  **Empress** (two queens).

**Crabber** — *Drops pots across the bay floor, then empties them onto the monsters.*
- Archetype: Trapper + Handler
- Theme: Jersey Shore crabber · the job, fought literally
- Hook: Placed objects and Pack. Crab pots are traps that catch monsters and fill up with crabs; caught crabs can
  be kept as pets.
- Resources: mana, plus a Catch bar that fills each time a pot snaps shut.
- Passive **Bushel**: you keep up to 2 crab pets (more as the class grows). Each full pot adds one crab, up to the
  limit.
- Primary **Crab Line** (projectile, free): a weighted line flung toward the cursor; it pulls small monsters a step
  toward you.
- Signature **Drop Pot** (placed object, mana, short): a pot at the cursor; the first monster to walk over it is
  rooted for 3 seconds and pinched over time.
- Answer **Sideways** (dash, mana, medium): a quick sideways scuttle that leaves your crabs snapping at whatever was
  chasing you.
- Big move **Dump the Bushel** (shape at cursor, full Catch bar, long): every pot you have placed bursts, and a wave
  of crabs swarms the area for 6 seconds.
- Path: **Old Bay**: a cloud of spice that makes monsters vulnerable · **Bait Bag**: monsters are drawn toward a
  pot · **Shell Armour**: a crab pet clings to an ally and shields them · **King Crab**: one crab pet grows huge and
  taunts monsters.
- Stats: Dexterity / Charisma. Skills: traps, animal handling.
- Drawback: your pots and crabs are weak out of water areas; pinch damage halves on dry stone floors.
- Offered when: set a lot of traps, or caught creatures on the Shore.
- Tier 2: **Bay Baron**. Crab Line becomes **Trotline** (hooks three monsters at once). Drop Pot becomes **Pot
  Line** (places three pots in a row). Sideways becomes **Molt** (leave a crab-shell decoy behind). Dump the Bushel
  becomes **Blue Claw Tide** (crabs stay as pets for the rest of the fight).

**Toll Token Tosser** — *Flicks tokens off every wall in the room and leaves monsters spitting teeth.*
- Archetype: Marksman
- Theme: toll collector's token jar · the job's tool, in your hands
- Hook: Combo with luck. Tokens ricochet; every bounce has a chance to bounce again, and a lucky streak builds
  Jackpot.
- Resources: mana, plus Jackpot, a bar that fills with every extra bounce.
- Passive **Token on a String**: one token is tied to your wrist and snaps back after each throw, so your primary
  never runs out.
- Primary **Flick** (projectile, free): a token toward the cursor that bounces off walls and monsters; each bounce
  has a 40% chance of another.
- Signature **Exact Change** (projectile, mana, short): three tokens that all hit the same monster, bouncing off it
  and back; each hit chips its teeth, making it wounded.
- Answer **String Swing** (circle around you, mana, medium): whirl the token on its string to knock back everything
  near you.
- Big move **Jackpot** (shape at cursor, full Jackpot bar, long): a shower of tokens rains on an area, every one
  bouncing.
- Path: **Slug**: a fake token that stuns the first monster hit · **Heads or Tails**: your next throw does double
  damage or nothing · **Token Belt**: three strings, three snap-back tokens · **Lucky Penny**: a bounce that hits a
  wounded monster always bounces again.
- Stats: Dexterity / Charisma. Skills: ranged weapons, aim, tricks.
- Drawback: luck works both ways; 10% of throws fizzle and drop at your feet.
- Offered when: threw a lot of small objects, or gambled loot boxes.
- Tier 2: **Turnpike Treasurer**. Flick becomes **Ricochet** (60% chance per bounce). Exact Change becomes **Bulk
  Fare** (five tokens). String Swing becomes **Chain Swing** (pulls monsters in, then knocks them away). Jackpot
  becomes **Progressive Jackpot** (grows each time it is used in the same fight).

Why these work: the archetype matches what the kit does; the hook is named and defined; every ability comes from
something the job really does; each kit has a primary, a hook ability, an escape and a big moment; costs and
shapes are stated; the drawback bites in a fight; the tier 2 grows every starter ability instead of replacing it.

## 10. Self-check before handing a class in

- [ ] Could you play it with only a mouse and hotbar, no typing?
- [ ] Is every ability built from one of the shapes in section 1b?
- [ ] Does it have a primary, a signature, an answer, a big move and a passive?
- [ ] Is there a way to survive (defence or movement) in the starter kit?
- [ ] Does every ability state its cost and cooldown?
- [ ] Does the archetype (or both archetypes) match what the kit does?
- [ ] Is the hook named from the menu and defined?
- [ ] Does each ability come from something the job really does?
- [ ] Are there 4 path abilities, and does tier 2 grow each starter ability?
- [ ] Does the drawback hurt during a fight?
- [ ] No vehicle, no audience mechanic, no exact timing, no turns, no reused names?
- [ ] Does the tagline avoid "X as a Y", "X is a Y" and "X, but Y"?
- [ ] Is it worth picking?

## 11. A prompt to start with

> You are writing classes for an isometric pixel-art ARPG in the style of Diablo and Path of Exile 2. Read section
> 1b, "How a fight plays", first: every class must work inside it. Then use the guide exactly: its rules, its
> menus, its tone and its output template, with a full kit for every class. Write 5 new classes for the
> [archetype] archetype. Use 5 different real jobs, not any already written, and at least 3 different hooks. Make
> 1 of them outlandish and the rest grounded. After writing them, run the self-check on each one and fix anything
> that fails before showing me the final list.

Ask for one archetype at a time, about 5 classes per request now that each class has a full kit. Read each batch before asking for the next, and
tell the model what you liked and disliked so the next batch improves.
