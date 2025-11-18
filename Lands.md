There are nine types of lands in the game.
Each land has its own alignment and unique unit types associated with it. These units can be recruited if [Barracks](Buildings#%EF%B8%8F-barracks) are constructed on that land.
## Gold Production
Every land produces gold for its owner.
* The base gold value of each land is randomly determined at the start of the game.
* Each land type has its own predefined gold production range.
## Alignment Bonuses
* Lawful players:
  * Receive 1.3× gold from any lawful land under their control.
  * Receive only 0.8× gold from chaotic lands.
* Chaotic players:
  * Receive 2.0× gold from all chaotic lands.
  * Receive only 0.5× gold from lawful lands.

## Additional Income Mechanics
* **Stronghold Control Area**: Only lands within 1 hex distance of a player's stronghold generate income.
* **Chaotic Player Penalty**: Chaotic players receive only 0.8× income from lands that don't have a stronghold built on them.
## Land Types
<table>
  <!-- Alignment header for first row -->
  <tr>
    <td colspan="2"><b>⚖️ Lawful Alignment</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/mountains.png" width="200" alt="Mountains"/>
    </td>
    <td>
      <h3>Mountains</h3>
      <b>Produce:</b> wardhands, dwarfs, ballista, catapult, ⭐Hammerlord<br>
      <b>Income:</b> 900-1150
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/greenforest.png" width="200" alt="Green Forest"/>
    </td>
    <td>
      <h3>Green Forest</h3>
      <b>Produce:</b> wardhands, elfs, ballista, catapult, ⭐Ranger<br>
      <b>Income:</b> 800-950
    </td>
  </tr>
  <!-- Alignment header for second row -->
  <tr>
    <td colspan="2"><b>⚪ Neutral Alignment</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/plains.png" width="200" alt="Plains"/>
    </td>
    <td>
      <h3>Plains</h3>
      <b>Produce:</b> wardhands, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 650-1000
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/hills.png" width="200" alt="Hills"/>
    </td>
    <td>
      <h3>Hills</h3>
      <b>Produce:</b> wardhands, halflings, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 500-700
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/desert.png" width="200" alt="Desert"/>
    </td>
    <td>
      <h3>Desert</h3>
      <b>Produce:</b> wardhands, ballista, catapult, ⭐Fighter, ⭐Ogr, ⭐Hammerlord, ⭐Ranger<br>
      <b>Income:</b> 150-270
    </td>
  </tr>
  <!-- Alignment header for third row -->
  <tr>
    <td colspan="2"><b>☠️ Chaotic Alignment</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/darkforest.png" width="200" alt="Dark Forest"/>
    </td>
    <td>
      <h3>Dark Forest</h3>
      <b>Produce:</b> wardhands, dark elfs, ballista, catapult, ⭐Shadow Blade<br>
      <b>Income:</b> 800-950
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/swamp.png" width="200" alt="Swamp"/>
    </td>
    <td>
      <h3>Swamp</h3>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 350-550
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>Special Lands</b></td>
  </tr>
  <tr>
    <td colspan="2"><b>🔴 Red Mana</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/lava.png" width="200" alt="Lava"/>
    </td>
    <td>
      <h3>Lava</h3>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/volcano.png" width="200" alt="Volcano"/>
    </td>
    <td>
      <h3>Volcano</h3>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>⚪ White Mana – Order, Light, Purity</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/sunspire-peaks.png" width="200" alt="Sunspire Peaks"/>
    </td>
    <td>
      <h3>Sunspire Peaks</h3>
Tall, radiant white cliffs or mountains that gleam in sunlight.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, dwarfs, ballista, catapult, ⭐Hammerlord<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/golden-plains.png" width="200" alt="Golden Plains"/>
    </td>
    <td>
      <h3>Golden Plains</h3>
Open grasslands bathed in warm light, fertile and serene.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, dwarfs, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>🔵 Blue Mana – Knowledge, Illusion, Stillness</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/crystal-basin.png" width="200" alt="Crystal Basin"/>
    </td>
    <td>
      <h3>Crystal Basin</h3>
A hollow valley filled with shimmering crystals and mist, reflecting the sky.<br><br>
      <b>Alignment:</b> Neutral<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/misty-glades.png" width="200" alt="Misty Glades"/>
    </td>
    <td>
      <h3>Misty Glades</h3>
Cool wetlands or quiet meadows shrouded in bluish fog.<br><br>
      <b>Alignment:</b> Neutral<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, warriors, ballista, catapult, ⭐Fighter<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>🟢 Green Mana – Growth, Life, Wild Nature</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/heartwood-grove.png" width="200" alt="Heartwood Grove"/>
    </td>
    <td>
      <h3>Heartwood Grove</h3>
An ancient, dense forest where colossal trees radiate life energy.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, elfs, ballista, catapult, ⭐Ranger<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/verdant-glade.png" width="200" alt="Verdant Glade"/>
    </td>
    <td>
      <h3>Verdant Glade</h3>
Lush, overgrown woodland full of vines, moss, and wild flora.<br><br>
      <b>Alignment:</b> Lawful<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, elfs, ballista, catapult, ⭐Ranger<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
  <tr>
    <td colspan="2"><b>⚫ Black Mana – Death, Decay, Shadow</b></td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/shadow-mire.png" width="200" alt="Shadow Mire"/>
    </td>
    <td>
      <h3>Shadow Mire</h3>
A deep, stagnant bog with black water and twisted roots.<br><br>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 1000
    </td>
  </tr>
  <tr>
    <td style="width: 200px">
      <img src="https://github.com/j8kin/fantasy-empires-wars/blob/master/src/assets/lands/blighted-fen.png" width="200" alt="Blighted Fen"/>
    </td>
    <td>
      <h3>Blighted Fen</h3>
Rotting marshlands with sickly vegetation and dark fog.<br><br>
      <b>Alignment:</b> Chaotic<br>
      <b>Speciality:</b> (TBD)<br>
      <b>Produce:</b> wardhands, orcs, ballista, catapult, ⭐Ogr<br>
      <b>Income:</b> 500-600
    </td>
  </tr>
</table>
