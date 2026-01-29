# Fantasy Empires Wars — Game Design Overview

Welcome to the Fantasy Empires Wars wiki. \
**Fantasy Empires Wars** is a turn-based, single-player, empire-scale strategy game with strong emphasis on:

- territorial control
- asymmetric factions
- doctrine-driven progression
- meaningful strategic scouting and positioning

The player competes against AI-controlled empires on a hex-based map, managing lands, armies, heroes, doctrines, and
magic.

---

## Core Concepts

- **PlayerProfile** defines identity (race, alignment, doctrine, traits)
- **Doctrine** determines long-term strategy and progression
- **Traits** define recruitment rules, restrictions, and bonuses
- **Lands** are dynamic (can be corrupted, contested, liberated)
- **Heroes** are unique leaders, not stack fillers
- **Armies** consist of regular units, heroes, and war machines
- **Magic** is powerful but restricted by doctrine and traits

---

## User Interface

The main window consists of two primary areas:

- Top Panel
- Strategy Map

### Top Panel

The Top Panel displays high-level strategic information:

- Current player profile (avatar, doctrine, alignment)
- Empire status (gold, upkeep, mana income)
- Available mana by type
- Known opponents and their status

### Player Character

When starting a new game, the player selects a Player Profile, which defines:

- alignment
- race (mostly cosmetic / lore-driven)
- doctrine
- starting traits

A **starting hero** corresponding to the selected profile is created in the player’s homeland. \
Clicking the player avatar opens an empire overview (economy, doctrines, traits, known lands).

---

### Strategy Map

The Strategy Map is a **hexagonal map** composed of **Lands**. \
Each land represents a strategic territory that can be:

- controlled
- contested
- corrupted
- fortified

#### Lands

Each land has:

- a type
- an alignment
- a gold production range
- a control state
- optional corruption
- optional buildings

#### Land Types

- Green Forest (Lawful) — Elven homeland
- Mountains (Lawful) — Dwarven homeland
- Plains (Neutral) — Human homeland
- Hills (Neutral) — Halfling homeland
- Swamp (Chaotic) — Orc homeland
- Dark Forest (Chaotic) — Dark Elf homeland
- Volcano / Lava – Pyromancer homeland

#### Gold Production

- Gold production is determined during map generation.
- Production depends on distance to a Stronghold and control status.

#### Control Rules

- A land is controlled if it is within influence range of a Stronghold or occupied by an army.
- Lands outside influence range do not generate gold.
- Control can change dynamically during the game.

#### Corruption

- Lands may become corrupted via spells or effects.
- Corruption alters:
    - recruitable units
    - alignment effects
    - strategic value
- Corruption is reversible through gameplay.

#### Buildings

Each land may contain at most one building.

##### Stronghold

The core building of territorial control.

- Defines the empire’s influence radius
- Enables gold production in nearby lands
- Prevents enemy construction nearby
- Required to build other structures

If a Stronghold is destroyed:

- nearby lands lose control
- buildings may become inactive or destroyed

##### Barracks

Allows recruitment of:

- regular combat units
- non-mage heroes
- war machines

Recruitment options depend on:

- land type
- land corruption
- player traits
- doctrine

##### Mage Tower

Allows recruitment of:

- mage heroes
- could enables mana production

Availability depends on:

- doctrine
- alignment
- traits
- land state

##### Watch Tower

- Reveals fog of war in a wide radius
- Provides strategic scouting advantage

##### Walls and Fortifications

- Provide defensive bonuses
- Restrict movement and attacks
- Can be damaged or destroyed by siege weapons or magic

Each building has:

- construction cost
- upkeep cost

---

### Units

Units are divided into three major categories:

- Regular Units
  -Heroes
  -War Machines

#### Regular Units

Regular units are recruited in stacks and may progress through ranks:

- Regular
- Veteran
- Elite (unless restricted by doctrine)

Recruitment depends on:

- land type
- corruption state
- player traits
- doctrine
  Examples:
- Humans, Elves, Dwarves, Orcs, Dark Elves, Halflings
- Undead (special rules)

Undead

- Created through necromantic magic or special artifacts
- Cannot be promoted

#### War Machines

War machines are separate from regular units.

- Require regular units to operate
- Cannot move alone through hostile territory
- Have limited durability (battle usage count)
- Can be captured or abandoned in battle

Examples:

- Ballista
- Catapult
- Battering Ram
- Siege Tower

#### Heroes

Heroes are unique, powerful units.

- Represented as single entities
- Gain levels through survival and actions
- Level affects combat and abilities
- Heroes are limited by combined level thresholds, not raw count

Hero types include:

- Melee heroes
- Mage heroes
- Special doctrine-related heroes

Heroes may:

- lead armies
- participate in battles
- cast spells
- embark on hero quests

---

### Hero Quests

Heroes may be sent on quests to:

- gain experience
- obtain artifacts
- unlock strategic advantages

Quest outcomes are semi-random and influenced by:

- hero level
- doctrine
- traits

---

## Combat

Combat can be:

- manual (later)
- automatic (initial implementation)

### Automatic battles:

- use ranged and melee phases
- account for unit stats, speed, and doctrine
- produce deterministic but varied outcomes

Buildings and terrain are planned for later integration.

## Progression & Strategy

The game emphasizes:

- long-term planning via doctrines
- asymmetric playstyles
- meaningful territorial decisions
- controlled scouting and expansion

Every faction is viable but plays differently.