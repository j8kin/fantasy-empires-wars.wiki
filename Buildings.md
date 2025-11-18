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

<table>
<tr>
<td colspan="2">
<h3>Building Demolition </h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/demolish.png" width="200" alt="Demolition" />
</td>
<td>
Before constructing another building on the same territory, the existing building must be destroyed.<br><br>
<b>Cost</b><br>
5000 gold<br>
</td>
</tr>
<tr>
<td colspan="2">
<h3>Stronghold</h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/stronghold.png" width="200" alt="Stronghold" />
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
<ul>
<li>Can be constructed only on:
<ul>
<li>Territories owned by the player, or</li>
<li>Territories occupied by the player’s army,</li>
</ul>
</li>
<li>Provided there are no other Strongholds on neighboring territories.</li>
</ul>

&nbsp;&nbsp;<b>Resource Production</b>
<ul>
<li>Land with the Stronghold produces 100% gold.</li>
<li>Lands in radius 1 produce 90% gold.</li>
<li>Lands in radius 2 produce 80% gold.</li>
</ul>

&nbsp;&nbsp;<b> Destruction </b>
<ul>
<li>If the Stronghold is destroyed (magically or during a siege):
<ul>
<li>All lands within radius 2 become neutral,</li>
<li>Unless there are other Strongholds controlling them.</li>
</ul>
</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2">
<h3>Barracks</h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/barracks.png" width="200" alt="Barracks"/>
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
</td>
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
<tr>
<td colspan="2">
<h3>Mage-Tower</h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-white.png" width="200" alt="Mage-Tower"/><br>
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-blue.png" width="200" alt="Mage-Tower"/><br>
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-green.png" width="200" alt="Mage-Tower"/><br>
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-red.png" width="200" alt="Mage-Tower"/><br>
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/magic-tower-black.png" width="200" alt="Mage-Tower"/>
</td>
<td>
Magic Heroes can be recruited only in the Mage-Tower.<br>
Available heroes depend on the Land Type (see <a href="Lands">Lands</a>) and the Player's Alignment.<br>
There are five types of Mage-Towers: ⚪ White, 🟢 Green, 🔵 Blue, 🔴 Red, ⚫ Black.<br><br>
<b>Build Cost</b><br>
15000 gold<br>
<b>Maintenance Cost</b><br>
2000 gold
</td>
</tr>
<tr>
<td colspan="2">
<b>Recrute</b>
<ul>
<li>One recruitment slot</li>
<li>Recruitment time: 3 turn</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2">
<b>Additional Rules</b><br><br>

<b>Alignment Restrictions</b>
<ul>
<li>Lawful characters can build: White, Green, Blue.</li>
<li>Neutral characters can build: Blue, Green, Red.</li>
<li>Chaotic characters can build: Black, Red, Blue.</li>
</ul>

<b>Land Restrictions</b>
<ul>
<li>White Tower &rarr; can be built only on <a href="Lands#plains">Plains</a> and <a href="Lands#mountains">Mountains</a>.</li>
<li>Green Tower &rarr; can be built only on <a href="Lands#green-forest">Green Forest</a> and <a href="Lands#dark-forest">Dark Forest</a>.</li>
<li>Blue Tower &rarr; can be built only on <a href="Lands#hills">Hills</a>.</li>
<li>Red Tower &rarr; can be built only on <a href="Lands#lava">Lava</a>, <a href="Lands#volcano">Volcano</a>, and <a href="Lands#mountains">Mountains</a>.</li>
<li>Black Tower &rarr; can be built only on <a href="Lands#swamp">Swamp</a> and <a href="Lands#desert">Desert</a>.</li>
</ul>

<b>Special Character Abilities</b>
<ul>
<li>Cleric &rarr; can build White Towers on any Land.</li>
<li>Druid &rarr; can build Green Towers on any Land.</li>
<li>Enchanter &rarr; can build Blue Towers on any Land.</li>
<li>Pyromaster &rarr; can build Red Towers on any Land.</li>
<li>Necromancer &rarr; can build Black Towers on any Land.</li>
</ul>

<b>Capture and Recruitment Rules</b>
<ul>
<li>Players can recruit non-alignment heroes only if the number of aligned heroes exceeds the number of non-alignment heroes.</li>
<li>Recruiting non-aligned heroes takes +1 additional turn.</li>
<li>If a territory with a non-alignment tower is captured, the tower is destroyed.
<ul>
<li>Example: A Cleric builds a White Tower on a Swamp &rarr; if a non-Cleric player captures it, the White Tower is destroyed.</li>
</ul>
</li>
<li>If a tower is constructed on its native land type and the territory is captured, the new owner can recruit the related Mages.
<ul>
<li>Example: A Cleric builds a White Tower on Plains &rarr; if a Necromancer captures this land, they can recruit Clerics.</li>
</ul>
</li>
</ul>
</td>
</tr>
<tr>
<td colspan="2">
<h3>Watch Tower</h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/watchtower.png" width="200" alt="Watch Tower"/>
</td>
<td>
Provides vision over neighboring territories in Radius 3 (?).<br>
For Necromancer player add fog of war on the same radius if it is turn on in game settings.<br><br>
<b>Build Cost</b><br>
5000 gold<br>
<b>Maintenance Cost</b><br>
300 gold
</td>
</tr>
<tr>
<td colspan="2">
<h3>Outpost</h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/outpost.png" width="200" alt="Outpost"/>
</td>
<td>
The army stationed at the outpost becomes the defender for all border lands within a radius of 4.<br><br>
<b>Build Cost</b><br>
10000 gold<br>
<b>Maintenance Cost</b><br>
1000 gold
</td>
</tr>
<tr>
<td colspan="2">
<b>Additional Rules</b><br><br>

If there are no walls between the outpost and the defending land, a penalty is applied to the number of army units involved in the defense (Heroes are not affected, only regular units):
<ul>
<li>Distance 1 &ndash; 90% of the garrison units participate in the defense (10% army not involved in battle will survive in any cases).</li>
<li>Distance 2 &ndash; 80%</li>
<li>Distance 3 &ndash; 70%</li>
<li>Distance 4 &ndash; 60%</li>
</ul>
If walls are present along the entire path between the outpost and the defending land, no penalty is applied.
</td>
</tr>
<tr>
<td colspan="2">
<h3>Wall</h3>
</td>
</tr>
<tr>
<td style="width: 200px">
<img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/buildings/wall.png" width="200" alt="Wall"/>
</td>
<td>
Defensive structure.<br>
Can be built only on border territories.<br><br>
<b>Build Cost</b><br>
5000 gold<br>
<b>Maintenance Cost</b><br>
100 gold
</td>
</tr>
<tr>
<td colspan="2">
<b>Additional Rules</b>
<ul>
<li>During battle defending units gain defense bonus when battle result calculated automatically</li>
<li>If interactive battle used (<em>TBD</em>) then Battle field contain wall and all troops behind the wall get defense bonus</li>
</ul>
</td>
</tr>
</table>