# Buildings
Buildings play a very important role in the game.
## Construction Rules
* Cost: Buildings require resources to build and maintain, except for the Stronghold.
* Influences: Player alignment and existing buildings may affect construction and maintenance costs.
* Ownership: Players can build only on territories they own.
* Limit: Only one building can be constructed per territory, except walls.
* Walls: Can be built only on border territories.
## Demolition Rules
* Prerequisite: Before constructing another building on the same territory, the existing building must be destroyed.
* Duration: Demolition takes one turn.
* Stronghold: Automatically destroyed if a player occupies an enemy territory with a Stronghold.
* Cost: Demolition may incur a cost (to be determined).
## Building Types
### 🏰 Stronghold
**Main building of a territory.**
Essential for controlling the territory.
**Territory Control**
* All territories within radius 2 around the Stronghold become the player’s territory.
  * For Necromancer player add fog of war on Radius 3 if fog of war turn on in game settings
* If a neighboring territory:
  * Was previously controlled by another player,
  * Has no buildings, and
  * Is closer to the new Stronghold than to the old one,its ownership changes to the new player.

**Construction Rules**
* Can be constructed only on:
  * Territories owned by the player, or
  * Territories occupied by the player’s army,
* Provided there are no other Strongholds on neighboring territories.

**Resource Production**
* Land with the Stronghold produces 100% gold.
* Lands in radius 1 produce 90% gold.
* Lands in radius 2 produce 80% gold.

**Destruction**
* If the Stronghold is destroyed (magically or during a siege):
  * All lands within radius 2 become neutral,
  * Unless there are other Strongholds controlling them.

### 🏗️ Barracks
Trains units for the player’s army.
* Available units depend on the Land Type (see the Land Type wiki page) and the Player Alignment:
  * Chaotic players cannot recruit lawful units, and lawful players cannot recruit chaotic units.
* Neutral players can recruit units of any alignment only if the current number of non-neutral units is less than the number of neutral-aligned units.
  * Recruiting non-aligned units takes 1 additional turn.
* War machines (Ballista, Catapult) can be recruited in any territory.
* Non-magic Heroes can be recruited in Barracks associated with the territory type.

### 🔮 Mage-Tower
Magic Heroes can be recruited only in the Mage-Tower.
* Available heroes depend on the Land Type (see the Land Type wiki page) and the Player’s Alignment.
* Players with neutral alignment can recruit non-neutral heroes only if the number of neutral-aligned heroes exceeds the number of non-neutral heroes.
* Recruiting non-aligned heroes takes 1 additional turn.
### 🏹 Watch Tower
Provides vision over neighboring territories in Radius 3 (?).
For Necromancer player add fog of war on the same radius if it is turn on in game settings.
### ⛺ Outpost
Extends the player’s control into new areas.
Can be upgraded into stronger buildings later.
### 🛡️ Wall
Defensive structure.
Can be built only on border territories.