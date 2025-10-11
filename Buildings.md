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

<table>
  <tr>
    <td colspan="2">
      <h3>Stronghold</h3>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/stronghold.png" width="150" alt="Stronghold"/>
    </td>
    <td>  
      <b>Main building of a territory.</b><br>
      Essential for controlling the territory.<br><br>
      <b>Build Cost</b><br>
      15000 gold<br>
      <b>Maintenance Cost</b><br>
      no maintenance cost
    </td>
  </tr>
  <tr>
    <td colspan="2">
<b>Additional Rules</b>

&nbsp;&nbsp;<b>Territory Control</b>
<ul>
  <li>All territories within radius 2 around the Stronghold become the player’s territory.
    <ul>
      <li>For Necromancer player add fog of war on Radius 3 if fog of war turn on in game settings</li>
    </ul>
  </li>
  <li>If a neighboring territory:
    <ul>
      <li>Was previously controlled by another player</li>
      <li>Has no buildings, and</li>
      <li>Is closer to the new Stronghold than to the old one,its ownership changes to the new player</li>
    </ul>
  </li>
</ul>

&nbsp;&nbsp;<b>Construction Rules</b>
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

    </td>
  </tr>
  <tr>
    <td colspan="2">
      <h3>Barracks</h3>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/barracks.png" width="150" alt="Barracks"/>
    </td>
    <td>  
      Trains units for the player’s army.<br><br>
      <b>Build Cost</b><br>
      15000 gold<br>
      <b>Maintenance Cost</b><br>
      1000 gold
    </td>
  </tr>

  <tr>
    <td colspan="2">
      <b>Recrute</b>
      <ul>
        <li>Three recruitment slots</li>
        <li>Recruitment time:
          <ul>
            <li>Melee combat units: 1 turn - 20 units</li>
            <li>Range combat units: 2 turns - 20 units</li>
            <li>War machines (Ballista/Catapult): 3 turns - 1 unit</li>
            <li>Melee Hero: 2 turns - 1 unit</li>
          </ul>
        </li>
      </ul>
    <td>
  </tr>
  <tr>
    <td colspan="2">
      <b>Additional Rules</b>
      <ul>
        <li>Available units depend on the Land Type (see the Land Type wiki page) and the Player Alignment:
          <ul>
            <li>Chaotic players cannot recruit lawful units, and lawful players cannot recruit chaotic units.</li>
          </ul>
        </li>
        <li>Neutral players can recruit units of any alignment
          <ul>
            <li>Current number of non-neutral units is less than the number of neutral-aligned units.</li>
            <li>Recruiting non-aligned units takes 1 additional turn.</li>
          </ul>
        </li>
        <li>War machines (Ballista, Catapult) can be recruited in any territory.</li>
        <li>Non-magic Heroes can be recruited in Barracks associated with the territory type.</li>
      </ul>
    </td>
  </tr>
</table>

***

### 🔮 Mage-Tower
Magic Heroes can be recruited only in the Mage-Tower.
* Available heroes depend on the Land Type (see [Lands](Lands)) and the Player’s Alignment.
* There are five types of Mage-Towers: White, Green, Blue, Red, Black.

**Alignment Restrictions**
* Lawful characters can build: White, Green, Blue.
* Neutral characters can build: Blue, Green, Red.
* Chaotic characters can build: Black, Red, Blue.

**Land Restrictions**
* White Tower → can be built only on [Plains](Lands#plains) and [Mountains](Lands#mountains).
* Green Tower → can be built only on [Green Forest](Lands#green-forest) and [Dark Forest](Lands#dark-forest).
* Blue Tower → can be built only on [Hills](Lands#hills).
* Red Tower → can be built only on [Lava](Lands#lava), [Volcano](Lands#volcano), and [Mountains](Lands#mountains).
* Black Tower → can be built only on [Swamp](Lands#swamp) and [Desert](Lands#desert).

**Special Character Abilities**
* Cleric → can build White Towers on any Land.
* Druid → can build Green Towers on any Land.
* Enchanter → can build Blue Towers on any Land.
* Pyromaster → can build Red Towers on any Land.
* Necromancer → can build Black Towers on any Land.

**Additional Rules**
* Players can recruit non-alignment heroes only if the number of aligned heroes exceeds the number of non-alignment heroes.
* Recruiting non-aligned heroes takes +1 additional turn.
* If a territory with a non-alignment tower is captured, the tower is destroyed.
  * Example: A Cleric builds a White Tower on a Swamp → if a non-Cleric player captures it, the White Tower is destroyed.
* If a tower is constructed on its native land type and the territory is captured, the new owner can recruit the related Mages.
  * Example: A Cleric builds a White Tower on Plains → if a Necromancer captures this land, they can recruit Clerics.

**Cost to build**
* 15000 gold

**Maintenance Cost**
* 2000 gold

**Recrute**
* One recruitment slot
* Recruitment time: 3 turn

***

### 🛡️ Watch Tower
Provides vision over neighboring territories in Radius 3 (?). <br>
For Necromancer player add fog of war on the same radius if it is turn on in game settings.

**Cost to build**
* 5000 gold

**Maintenance Cost**
* 300 gold

***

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

***

### 🧱 Wall
Defensive structure.
Can be built only on border territories. <br>
During battle defending units gain defense bonus when battle result calculated automatically<br>
If interactive battle used (<TBD>) then Battle field contain wall and all troops behind the wall get defense bonus

**Cost to build**
* 5000 gold

**Maintenance Cost**
* 100 gold