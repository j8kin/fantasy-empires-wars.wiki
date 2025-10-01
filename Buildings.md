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
* Non-Player alignment penalty cost +5000 gold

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

**Cost to build**
* 15000 gold
 
### ⚔️ Barracks
Trains units for the player’s army.
* Available units depend on the Land Type (see the Land Type wiki page) and the Player Alignment:
  * Chaotic players cannot recruit lawful units, and lawful players cannot recruit chaotic units.
* Neutral players can recruit units of any alignment only if the current number of non-neutral units is less than the number of neutral-aligned units.
  * Recruiting non-aligned units takes 1 additional turn.
* War machines (Ballista, Catapult) can be recruited in any territory.
* Non-magic Heroes can be recruited in Barracks associated with the territory type.

**Cost to build**
* 10000 gold

**Maintenance Cost**
* 1000 gold
 
### 🔮 Mage-Tower
Magic Heroes can be recruited only in the Mage-Tower.
* Available heroes depend on the Land Type (see the Land Type wiki page) and the Player’s Alignment.
* Players with neutral alignment can recruit non-neutral heroes only if the number of neutral-aligned heroes exceeds the number of non-neutral heroes.
* Recruiting non-aligned heroes takes 1 additional turn.

**Cost to build**
* 15000 gold

**Maintenance Cost**
* 2000 gold

### 🛡️ Watch Tower
Provides vision over neighboring territories in Radius 3 (?). <br>
For Necromancer player add fog of war on the same radius if it is turn on in game settings.

**Cost to build**
* 5000 gold

**Maintenance Cost**
* 300 gold

### ⛺ Outpost
The army stationed at the outpost becomes the defender for all border lands within a radius of 4. <br>
If there are no walls between the outpost and the defending land, a penalty is applied to the number of army units involved in the defense (Heroes are not affected, only regular units):
* Distance 1 – 90% of the garrison units participate in the defense (10% army not involved in battle will survive in any cases).
* Distance 2 – 80%
* Distance 3 – 70%
* Distance 4 – 60%
If walls are present along the entire path between the outpost and the defending land, no penalty is applied.

**Cost to build**
* 10000 gold

**Maintenance Cost**
* 1000 gold

### 🧱 Wall
Defensive structure.
Can be built only on border territories. <br>
During battle defending units gain defense bonus when battle result calculated automatically<br>
If interactive battle used (<TBD>) then Battle field contain wall and all troops behind the wall get defense bonus

**Cost to build**
* 5000 gold

**Maintenance Cost**
* 100 gold