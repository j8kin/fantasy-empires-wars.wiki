Buildings play a very important role in the game.

## Construction Rules
* Cost: Buildings require resources to build and maintain, except for the Stronghold.
* Influences: Player alignment and existing buildings may affect construction and maintenance costs.
* Ownership: Players can build only on territories they own.
* Limit: Only one building can be constructed per territory, except walls.
* Walls: Can be built only on border territories.

## Demolition Rules
* Prerequisite: Before constructing another building on the same territory, the existing building must be destroyed.
* Stronghold: Automatically destroyed if a player occupies an enemy territory with a Stronghold.

## Building Types

## 🔨 **Building Demolition**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![Building Demolition](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/demolish.png) | **Cost:** 5000 gold | Before constructing another building on the same territory, the existing building must be destroyed. |
## 🏰 **Stronghold**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![Stronghold](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/stronghold.png) | **Build Cost:** 15000 gold<br>**Maintenance Cost:** No maintenance cost | **Main building of a territory.** Essential for controlling the territory.<br><br>**Additional Rules**<br><br>**Territory Control**<br>• All territories within radius 2 around the Stronghold become the player's territory.<br>• For Necromancer player add fog of war on Radius 3 if fog of war turn on in game settings<br>• If a neighboring territory:<br>&nbsp;&nbsp;- Was previously controlled by another player<br>&nbsp;&nbsp;- Has no buildings, and<br>&nbsp;&nbsp;- Is closer to the new Stronghold than to the old one, its ownership changes to the new player<br><br>**Construction Rules**<br>• Can be constructed only on:<br>&nbsp;&nbsp;- Territories owned by the player, or<br>&nbsp;&nbsp;- Territories occupied by the player's army<br>• Provided there are no other Strongholds on neighboring territories.<br><br>**Resource Production**<br>• Land with the Stronghold produces 100% gold.<br>• Lands in radius 1 produce 90% gold.<br>• Lands in radius 2 produce 80% gold.<br><br>**Destruction**<br>• If the Stronghold is destroyed (magically or during a siege):<br>&nbsp;&nbsp;- All lands within radius 2 become neutral,<br>&nbsp;&nbsp;- Unless there are other Strongholds controlling them. |
## ⚔️ **Barracks**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![Barracks](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/barracks.png) | **Build Cost:** 15000 gold<br>**Maintenance Cost:** 1000 gold | Trains units for the player's army.<br><br>**Recruit**<br>• Three recruitment slots<br>• Recruitment time:<br>&nbsp;&nbsp;- Melee combat units: 1 turn - 20 units<br>&nbsp;&nbsp;- Range combat units: 2 turns - 20 units<br>&nbsp;&nbsp;- War machines (Ballista/Catapult): 3 turns - 1 unit<br>&nbsp;&nbsp;- Melee Hero: 2 turns - 1 unit<br><br>**Additional Rules**<br>• Available units depend on the Land Type (see the Land Type wiki page) and the Player Alignment:<br>&nbsp;&nbsp;- Chaotic players cannot recruit lawful units, and lawful players cannot recruit chaotic units.<br>• Neutral players can recruit units of any alignment<br>&nbsp;&nbsp;- Current number of non-neutral units is less than the number of neutral-aligned units.<br>&nbsp;&nbsp;- Recruiting non-aligned units takes 1 additional turn.<br>• War machines (Ballista, Catapult) can be recruited in any territory.<br>• Non-magic Heroes can be recruited in Barracks associated with the territory type. |
## 🔮 **Mage-Tower**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![White Mage-Tower](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-white.png)<br>![Blue Mage-Tower](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-blue.png)<br>![Green Mage-Tower](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-green.png)<br>![Red Mage-Tower](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-red.png)<br>![Black Mage-Tower](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-black.png) | **Build Cost:** 15000 gold<br>**Maintenance Cost:** 2000 gold<br><br>**Recruit**<br>• One recruitment slot<br>• Recruitment time: 3 turns | Magic Heroes can be recruited only in the Mage-Tower. Available heroes depend on the Land Type (see [Lands](Lands)) and the Player's Alignment. There are five types of Mage-Towers: ⚪ White, 🟢 Green, 🔵 Blue, 🔴 Red, ⚫ Black.<br><br>**Additional Rules**<br><br>**Alignment Restrictions**<br>• Lawful characters can build: White, Green, Blue.<br>• Neutral characters can build: Blue, Green, Red.<br>• Chaotic characters can build: Black, Red, Blue.<br><br>**Land Restrictions**<br>• White Tower → can be built only on [Plains](Lands#plains) and [Mountains](Lands#mountains).<br>• Green Tower → can be built only on [Green Forest](Lands#green-forest) and [Dark Forest](Lands#dark-forest).<br>• Blue Tower → can be built only on [Hills](Lands#hills).<br>• Red Tower → can be built only on [Lava](Lands#lava), [Volcano](Lands#volcano), and [Mountains](Lands#mountains).<br>• Black Tower → can be built only on [Swamp](Lands#swamp) and [Desert](Lands#desert).<br><br>**Special Character Abilities**<br>• Cleric → can build White Towers on any Land.<br>• Druid → can build Green Towers on any Land.<br>• Enchanter → can build Blue Towers on any Land.<br>• Pyromaster → can build Red Towers on any Land.<br>• Necromancer → can build Black Towers on any Land.<br><br>**Capture and Recruitment Rules**<br>• Players can recruit non-alignment heroes only if the number of aligned heroes exceeds the number of non-alignment heroes.<br>• Recruiting non-aligned heroes takes +1 additional turn.<br>• If a territory with a non-alignment tower is captured, the tower is destroyed.<br>&nbsp;&nbsp;- Example: A Cleric builds a White Tower on a Swamp → if a non-Cleric player captures it, the White Tower is destroyed.<br>• If a tower is constructed on its native land type and the territory is captured, the new owner can recruit the related Mages.<br>&nbsp;&nbsp;- Example: A Cleric builds a White Tower on Plains → if a Necromancer captures this land, they can recruit Clerics. |
## 👁️ **Watch Tower**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![Watch Tower](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/watchtower.png) | **Build Cost:** 5000 gold<br>**Maintenance Cost:** 300 gold | Provides vision over neighboring territories in Radius 3 (?). For Necromancer player add fog of war on the same radius if it is turn on in game settings. |
## 🏕️ **Outpost**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![Outpost](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/outpost.png) | **Build Cost:** 10000 gold<br>**Maintenance Cost:** 1000 gold | The army stationed at the outpost becomes the defender for all border lands within a radius of 4.<br><br>**Additional Rules**<br><br>If there are no walls between the outpost and the defending land, a penalty is applied to the number of army units involved in the defense (Heroes are not affected, only regular units):<br>• Distance 1 – 90% of the garrison units participate in the defense (10% army not involved in battle will survive in any cases).<br>• Distance 2 – 80%<br>• Distance 3 – 70%<br>• Distance 4 – 60%<br><br>If walls are present along the entire path between the outpost and the defending land, no penalty is applied. |
## 🏗️ **Wall**

|     Image     | Stats  | Description |
|---------------|--------|-------------|
| ![Wall](https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/wall.png) | **Build Cost:** 5000 gold<br>**Maintenance Cost:** 100 gold | Defensive structure. Can be built only on border territories.<br><br>**Additional Rules**<br>• During battle defending units gain defense bonus when battle result calculated automatically<br>• If interactive battle used (*TBD*) then Battle field contain wall and all troops behind the wall get defense bonus |