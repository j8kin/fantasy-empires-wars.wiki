# ⚔️ Heroes’ Quests

Heroes may be sent on perilous journeys beyond the borders of Orrivane.  
Each quest challenges their courage, faith, and cunning — and not all return.  
A hero may die, return empty-handed, or bring back treasures that shape the fate of empires.  
Even survival itself is a form of victory.

---

## 🗺️ Quest Types

| Quest Name                                                                                                                                               | Description                                                                                                                                    | Suggested Level Range | Notes                                                                                     |
|----------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|-------------------------------------------------------------------------------------------|
| **The Echoing Ruins**<br>![The Echoing Ruins](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/quest/the-echoing-ruins.png)          | Explore ancient battlefields where the echoes of fallen warriors whisper through the mist. Restless spirits guard relics of forgotten empires. | Level **1–5**         | Low danger, suitable for novice heroes. Rewards only **personal items**.                  |
| **The Whispering Grove**<br>![The Whispering Grove](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/quest/the-whispering-grove.png) | Venture into an ancient forest where the trees remember the dawn of time. Nature’s trials test the heart as much as the blade.                 | Level **6–10**        | Moderate danger. Heroes may return with both **personal** and **limited relics**.         |
| **The Abyssal Crypt**<br>![The Abyssal Crypt](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/quest/the-abyssal-crypt.png)          | Descend into cursed catacombs where death itself stirs. The air drips with lost magic, and each step echoes a prayer for mercy.                | Level **11–15**       | High danger. Yields **rare relics**, **heroic artifacts**, and possible **empire boons**. |
| **The Shattered Sky**<br>![The Shattered Sky](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/quest/the-shattered-sky.png)          | Pass beyond the mortal veil into fractured realms of pure mana. Only those of great power can survive its storms of creation.                  | Level **16–32**       | Extremely dangerous. Rewards only **empire artifacts** and **legendary relics**.          |

---

## 🎲 Quest Outcome Rules

### Survival Formula

Survival Chance = 80% + (Hero Level - 1 - (Quest Level - 1) × 5) × 5%

### Reward Formula

Reward Chance = 55% - (Quest Level - 1) × 5%

| Quest                    | Quest Level | Hero Level | Survival Chance | Reward Chance | Notes                                        |
|--------------------------|-------------|------------|-----------------|---------------|----------------------------------------------|
| **The Echoing Ruins**    | 1           | 1          | 80%             | 55%           | Low-level quest, moderate survival           |
|                          |             | 5          | 100%            | 55%           | Easy survival for level 5+ heroes            |
| **The Whispering Grove** | 2           | 1          | 55%             | 50%           | Dangerous for low-level heroes               |
|                          |             | 6          | 80%             | 50%           | Reasonable survival at appropriate level     |
|                          |             | 10+        | 100%            | 50%           | Safe for high-level heroes                   |
| **The Abyssal Crypt**    | 3           | 1          | 30%             | 45%           | Very dangerous for unprepared heroes         |
|                          |             | 11         | 80%             | 45%           | Appropriate challenge level                  |
|                          |             | 21+        | 100%            | 45%           | Guaranteed survival for veteran heroes       |
| **The Shattered Sky**    | 4           | 1          | 5%              | 40%           | Nearly impossible for low-level heroes       |
|                          |             | 16         | 80%             | 40%           | Challenging even for experienced heroes      |
|                          |             | 21+        | 100%            | 40%           | Only the most powerful heroes survive easily |

> **Note:** Heroes cannot exceed the level limit of their quest.
> Surviving heroes always gain **+1 level**, up to the quest's cap.

## 🧭 Quest Rewards

### 🛡️ Personal Artifacts

Small treasures that enhance a hero’s abilities.  
Found primarily in **The Echoing Ruins** and **The Whispering Grove**.

| Item                           | Effect                             | Lore                                                                                                     |
|--------------------------------|------------------------------------|----------------------------------------------------------------------------------------------------------|
| **Boots of the Windstrider**   | +2 speed                           | Woven from feathers of sky-born eagles, they hum with the breath of dawn itself.                         |
| **Gauntlets of the Ironheart** | +1-3 attack                        | Forged in molten stone by dwarven ancestors, they pulse with the rhythm of war.                          |
| **Amulet of Serenity**         | +1-3 defense                       | A crystal of purest calm, reflecting peace even in the heart of battle.                                  |
| **Helm of Insight**            | Reveals terrain in radius 2        | Bestowed by elven seers to those deemed worthy to see what others fear.                                  |
| **Ring of the Ascendant**      | Hero gains +2 levels instead of +1 | Forged from starlight that fell into mortal hands; it awakens hidden potential but hungers for ambition. |
| **Cloak of Shadows**           | +20% chance to evade damage        | Crafted by unseen hands in the dark between worlds; the air bends to its wearer’s will.                  |

---

### ✨ Usable Items (Limited Uses)

Items imbued with transient power.  
Can be found in **The Whispering Grove** or **The Abyssal Crypt**.

| Relic                     | Effect                                                                                           | Lore                                                                            |
|---------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| **Wand of Turning**       | Casts *Turn Undead* spell                                                                        | Glows faintly when darkness rises, whispering the forgotten prayers of light.   |
| **Orb of Storms**         | Casts *Tornado* spell                                                                            | Within its swirling mist sleeps the echo of a tempest god.                      |
| **Seed of Renewal**       | Restores one destroyed building. Even Stronghold on neutral land is restored                     | This seed sprouts overnight into a structure born of the world’s memory.        |
| **Crystal of Reflection** | Reflects the next hostile spell on land as surrounds with 50% chance to fail on surrounding land | Each use fractures it, until finally it shatters—taking the curse with it.      |
| **Phoenix Feather**       | Revives a fallen hero once                                                                       | Burns with immortal fire; rebirth always comes with the scent of ash.           |
| **Runestone of Insight**  | +50% spell damage for next cast                                                                  | Holds a word of creation itself, briefly lending divine strength to the caster. |

---

### 🏰 Relicts (Permanent)

Legendary treasures of Orrivane, found only in **The Abyssal Crypt** and **The Shattered Sky**.  
They alter the balance of realms, not just heroes.
Each relict could be one in the game

| Artifact                   | Effect                                                                                           | Lore                                                                                                                                                                                                                                                                                                                                                                                                      |
|----------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Mirror of Illusion**     | Enemy sees false army information                                                                | Once owned by Selene Duskwhisper; it reflects not truth but intention.                                                                                                                                                                                                                                                                                                                                    |
| **Banner of Unity**        | +25% income from all lands                                                                       | An ancient symbol of peace that rallies hearts even in distant provinces.                                                                                                                                                                                                                                                                                                                                 |
| **Heartstone of Orrivane** | +1 mana from the land's natural source for each controlled special land                          | Pulses with the rhythm of the living world — the first heartbeat of creation.                                                                                                                                                                                                                                                                                                                             |
| **Crown of Dominion**      | -15% building and recruitment cost empire-wide                                                   | Worn by the first High King, its weight commands the land itself.                                                                                                                                                                                                                                                                                                                                         |
| **Scepter of Tempests**    | Increases spell damage by 25%                                                                    | The air crackles with the echo of thunder whenever it’s raised.                                                                                                                                                                                                                                                                                                                                           |
| **Obsidian Chalice**       | Converts 10% of income into 0.2% of black mana                                                   | Said to be carved from a meteor; it thirsts for both power and blood.                                                                                                                                                                                                                                                                                                                                     |
| **Verdant Idol**           | All Green Mana spells cost 15% less                                                              | Covered in moss that never dies; druids whisper that it breathes.                                                                                                                                                                                                                                                                                                                                         |
| **Starwell Prism**         | Each offensive spell has a 15% chance to automatically repeat its effect on a nearby enemy land. | When the skies of Orrivane first fractured, shards of fallen starlight rained upon the world. One such fragment became the Starwell Prism — a crystal that remembers every surge of magic it has witnessed. When battle-mages unleash their power, the Prism sometimes hums in sympathy, echoing the spell toward another unsuspecting foe as if the stars themselves have chosen to intervene once more. |

---

| Quest                    | Personal Artifacts | Usable Items   | Relicts | Max Hero Level | Overall Reward Chance |
|--------------------------|--------------------|----------|------------------|----------------|-----------------------|
| **The Echoing Ruins**    | ✔️ (100%)          | ❌        | ❌                | 5              | 55%                   |
| **The Whispering Grove** | ✔️ (30%)           | ✔️ (70%) | ❌                | 10             | 50%                   |
| **The Abyssal Crypt**    | ✔️ (25%)           | ✔️ (55%) | ✔️ (20%)         | 15             | 45%                   |
| **The Shattered Sky**    | ❌                  | ✔️ (60%) | ✔️ (40%)         | 20             | 40%                   |

> **Note:** Percentages show the distribution of reward types when a reward is obtained.
> Empire Artifacts are obtained through personal items/artifacts that have empire-wide effects.

---

### 💭 Designer’s Notes

- High-level heroes always survive quests, but their **reward chances decrease** — they’ve already taken most of
  Orrivane’s luck.
- Some rare empire artifacts could have **alignment-based bonuses** in future updates (e.g. lawful kingdoms generate
  more gold, chaotic gain more mana).
- Future expansion idea: *“Epic Quests”* unlocked only by heroes with unique artifacts or completing specific storyline
  triggers.

---

